# Module 9 – Terraform CI/CD on GitHub Actions

Run Terraform through a GitHub Actions pipeline: fmt → validate → plan → apply → verify → destroy, all against floci running inside the runner VM.

---

# Setup

Create the lab branch in your existing repo and set up the project files.

```bash
git checkout -b cicd-floci
mkdir -p .github/workflows
```

## Project Layout

```
<your-repo>/
├── main.tf
├── .gitignore
├── site/
│   ├── index.html
│   └── error.html
└── lambda/
    └── lambda_function.py
```

## Create the site files

```bash
mkdir -p site

cat > site/index.html <<'EOF'
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>SYS-350 Course Site</title></head>
<body>
  <h1>Hello from S3</h1>
  <p>Deployed by Terraform from a GitHub Actions run.</p>
</body>
</html>
EOF

cat > site/error.html <<'EOF'
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>404 - Not Found</title></head>
<body>
  <h1>404 - Page Not Found</h1>
  <p>The requested key does not exist in this bucket.</p>
</body>
</html>
EOF
```

The `h1` must read `Hello from S3` exactly — the Verify step greps for that phrase.

## Create the Lambda handler

```bash
mkdir -p lambda

cat > lambda/lambda_function.py <<'EOF'
def lambda_handler(event, context):
    return {"statusCode": 200, "body": "ok"}
EOF
```

## Create main.tf

The provider block points all four AWS endpoints at `http://localhost:4566` where floci listens. Dummy credentials satisfy the provider, and the three `skip_*` flags prevent it from contacting real AWS. `s3_use_path_style = true` is required because DNS-based bucket hostnames don't resolve locally. Every resource is prefixed with `${var.student_name}-` so names don't collide on a shared server.

## .gitignore

```bash
cat > .gitignore <<'EOF'
.terraform/
terraform.tfstate*
lambda.zip
*.tfvars
EOF
```

`lambda.zip` stays out of git — CI builds it fresh on every run.

## First push

```bash
git add .
git commit -m "Terraform project: S3 site, DynamoDB, Lambda"
git push --set-upstream origin cicd-floci
```

No workflow yet, so nothing runs. The Actions tab stays empty.

---

# First Workflow: fmt and validate

Add `.github/workflows/cicd.yml` with five steps. The `branches: [cicd-floci]` filter means only pushes to this branch trigger a run — a push to `main` starts nothing at all.

```yaml
name: Terraform CI/CD

on:
  push:
    branches: [cicd-floci]
  pull_request:
    branches: [cicd-floci]

jobs:
  terraform:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Set up Terraform
        uses: hashicorp/setup-terraform@v3

      - name: Check formatting
        run: terraform fmt -check

      - name: Initialize
        run: terraform init -input=false

      - name: Validate configuration
        run: terraform validate -no-color
```

Push and watch the Actions tab go green.

## What each step does

- `actions/checkout@v4` copies the repo onto the runner VM
- `hashicorp/setup-terraform@v3` installs the Terraform CLI
- `terraform fmt -check` exits nonzero if any file is not formatted correctly
- `terraform init -input=false` downloads providers without prompting
- `terraform validate -no-color` checks for structural errors; `-no-color` keeps the log searchable

---

# floci in the Pipeline + Plan

Append two steps after Validate. floci starts as a `docker run` step instead of a `services:` container because service containers cannot mount volumes, and Lambda needs `/var/run/docker.sock`.

```yaml
      - name: Build Lambda package
        run: cd lambda && zip ../lambda.zip lambda_function.py

      - name: Start floci
        run: |
          docker run -d --name floci -p 4566:4566 \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -e FLOCI_SERVICES_UI_ENABLED=false \
            floci/floci:latest
          echo "Waiting for floci..."
          for i in $(seq 1 30); do
            if curl -sf http://localhost:4566/_floci/health > /dev/null; then
              echo "floci is healthy"
              exit 0
            fi
            sleep 2
          done
          echo "floci did not become healthy in time" >&2
          exit 1

      - name: Plan
        run: terraform plan -no-color -input=false -out=tfplan
```

The health-wait loop polls the `/_floci/health` endpoint every 2 seconds for up to 60 seconds. If floci doesn't answer in time, the step exits 1 and the job stops before Plan runs against a down emulator.

`-out=tfplan` saves the plan to a file. The Apply step in Lesson 5 consumes exactly that file — what you planned is what gets applied.

---

# Apply + Verify

Add the `env:` block at the job level so every step sees the same credentials and variable. Each `run:` step is a fresh shell, so an `export` from one step is gone by the next — job-level `env:` is the only way to share values across steps.

```yaml
env:
  AWS_ACCESS_KEY_ID: test
  AWS_SECRET_ACCESS_KEY: test
  AWS_DEFAULT_REGION: us-east-1
  TF_VAR_student_name: student
```

`TF_VAR_student_name` feeds the input variable in `main.tf` and expands in the curl URL at the same time.

Append the remaining steps:

```yaml
      - name: Apply
        if: github.event_name == 'push'
        run: terraform apply -input=false -auto-approve tfplan

      - name: Verify S3 website
        if: github.event_name == 'push'
        run: |
          curl -sf "http://localhost:4566/${TF_VAR_student_name}-course-website/index.html" | grep "Hello from S3"

      - name: Verify DynamoDB and Lambda
        if: github.event_name == 'push'
        run: |
          aws dynamodb list-tables --endpoint-url http://localhost:4566
          aws lambda list-functions --endpoint-url http://localhost:4566

      - name: Destroy
        if: github.event_name == 'push'
        run: terraform destroy -input=false -auto-approve
```

`if: github.event_name == 'push'` gates these steps so they only run on a direct push, not on a pull request. A PR run checks the change without deploying anything.

---

# Pull Requests and Gating

Branch off `cicd-floci`, edit the index page paragraph, and open a PR targeting `cicd-floci`.

```bash
git checkout cicd-floci
git checkout -b update-greeting
# edit site/index.html paragraph text
git add site/index.html
git commit -m "Reword the index page paragraph"
git push -u origin update-greeting
```

The PR run executes all steps through Plan, then skips Apply, both Verify steps, and Destroy — the `if:` condition evaluates to false because `github.event_name` is `'pull_request'`, not `'push'`. Merging the PR triggers a push run that goes all the way through Destroy.

---

# Complete Workflow

```yaml
name: Terraform CI/CD

on:
  push:
    branches: [cicd-floci]
  pull_request:
    branches: [cicd-floci]

env:
  AWS_ACCESS_KEY_ID: test
  AWS_SECRET_ACCESS_KEY: test
  AWS_DEFAULT_REGION: us-east-1
  TF_VAR_student_name: student

jobs:
  terraform:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Set up Terraform
        uses: hashicorp/setup-terraform@v3

      - name: Check formatting
        run: terraform fmt -check

      - name: Initialize
        run: terraform init -input=false

      - name: Validate configuration
        run: terraform validate -no-color

      - name: Build Lambda package
        run: cd lambda && zip ../lambda.zip lambda_function.py

      - name: Start floci
        run: |
          docker run -d --name floci -p 4566:4566 \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -e FLOCI_SERVICES_UI_ENABLED=false \
            floci/floci:latest
          echo "Waiting for floci..."
          for i in $(seq 1 30); do
            if curl -sf http://localhost:4566/_floci/health > /dev/null; then
              echo "floci is healthy"
              exit 0
            fi
            sleep 2
          done
          echo "floci did not become healthy in time" >&2
          exit 1

      - name: Plan
        run: terraform plan -no-color -input=false -out=tfplan

      - name: Apply
        if: github.event_name == 'push'
        run: terraform apply -input=false -auto-approve tfplan

      - name: Verify S3 website
        if: github.event_name == 'push'
        run: |
          curl -sf "http://localhost:4566/${TF_VAR_student_name}-course-website/index.html" | grep "Hello from S3"

      - name: Verify DynamoDB and Lambda
        if: github.event_name == 'push'
        run: |
          aws dynamodb list-tables --endpoint-url http://localhost:4566
          aws lambda list-functions --endpoint-url http://localhost:4566

      - name: Destroy
        if: github.event_name == 'push'
        run: terraform destroy -input=false -auto-approve
```

---

# Cleanup and the Bigger Picture

Destroy runs at the end of every push job even though the runner VM dies anyway. It proves the configuration can undo itself — a property real infrastructure depends on. Terraform builds the same dependency graph it uses for apply and walks it backwards, so the Lambda function is removed before the IAM role it assumes.

Three things in this lab differ from a production pipeline:

- **State** lives on the runner's disk and disappears with the VM. Real pipelines use a remote backend like an S3 bucket with a DynamoDB lock table.
- **Credentials** are dummy strings in the workflow file. Real pipelines use GitHub secrets or short-lived OIDC tokens — never keys committed to git.
- **Apply** runs on every push. Real pipelines gate apply behind branch protection and required reviews so only reviewed, merged code reaches production.


# Red Log Reading – Beats 1, 2, 3, and 5

## Beat 1 – Formatting

Broke `main.tf` by removing spaces around `=` on the bucket line. The Check formatting step went red and named the file.

```bash
# Broke this line:
bucket="${var.student_name}-course-website"

# Fixed with:
terraform fmt main.tf
```

<img width="701" height="82" alt="image" src="https://github.com/user-attachments/assets/ba973b88-b79f-4594-88af-8f2bfe6baf82" />


## Beat 2 – Validation

Changed `var.student_name` to `var.student_nam` in `main.tf`. The Validate configuration step went red with a reference to an undeclared variable.

<img width="1274" height="60" alt="image" src="https://github.com/user-attachments/assets/8bfc1230-8acf-4b26-988a-e115d1228bad" />

## Beat 3 – Missing skip flag

Deleted `skip_requesting_account_id = true` from the provider block. The Plan step went red with an STS credentials error — the provider tried to contact real AWS to verify the dummy credentials.

[screenshot: Beat 3 red run - Plan step expanded showing STS error]

## Beat 5 – Missing env block

Removed the job-level `env:` block from the workflow. The Verify S3 website step went red because `TF_VAR_student_name` was unset, so the curl URL expanded with an empty bucket name. Each `run:` step is a fresh shell, so variables must live in the job-level `env:` block to be available across all steps.

[screenshot: Beat 5 red run - Verify S3 website step expanded]

---

# Branch Filter Experiment

Pushed an empty commit to `main` — no run appeared in the Actions tab at all. Then pushed the same commit to `cicd-floci` and a run started immediately. The `branches: [cicd-floci]` filter in the `on:` block is what controls this. `push.branches` reads the branch being pushed to, and `pull_request.branches` reads the target branch of the PR.

[screenshot: Actions tab showing no run for the main push]

---

# Pull Request Flow

Created a feature branch off `cicd-floci`, edited the paragraph text in `site/index.html` without touching the `h1`, and opened a PR targeting `cicd-floci`.

```bash
git checkout cicd-floci
git checkout -b update-greeting
# edited site/index.html paragraph only
git push -u origin update-greeting
```

The PR run executed all steps through Plan, then showed Apply, Verify S3, Verify DynamoDB and Lambda, and Destroy as **skipped** — the `if: github.event_name == 'push'` condition evaluated to false because the event was `pull_request`.

[screenshot: PR run showing skipped steps]

After merging, the merge commit triggered a push run on `cicd-floci` that executed every step green including Apply and Destroy.

[screenshot: Final green run - all steps including Destroy]

---

# Troubleshooting

Beat 1 showed that formatting is enforced at the CI level — a misplaced space fails the pipeline before anything deploys. Beat 3 was the most instructive: removing one `skip_` flag caused the provider to leave floci's sphere and contact real AWS, which rejected the dummy credentials with an STS error. Reading that error backwards — STS → account lookup → missing skip flag — is the pattern for diagnosing provider configuration issues. Beat 5 showed that job-level environment variables are the only reliable way to share values across steps, since each `run:` step starts in a fresh shell.