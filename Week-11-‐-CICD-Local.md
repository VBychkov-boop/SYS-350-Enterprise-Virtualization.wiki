# Overview

This lab builds a two-lane GitHub Actions pipeline that lints, validates, policy-checks, and applies a Terraform configuration that provisions Windows VMs inside Docker containers using the Dockur image (dockurr/windows). The key challenge is keeping Terraform state persistent across pipeline runs on a shared lab host, something that doesn't work at all if you forget the backend block.

## Lesson 1 – Project Setup & Repo Structure
 
The lab started by cloning the starter repo and setting up the branch we'd work on throughout.
 
```bash
git clone https://github.com/VBychkov-boop/victoria-cicd-enterprise
cd victoria-cicd-enterprise
git checkout -b cicd-enterprise
```

My `terraform.tfvars` file defines all student-specific config services, VMs, and port assignments. My port range for this lab was **4000–4012**.
 
```hcl
student_name = "victoria"
networks     = ["devops", "internal", "web"]
services = {
  "gitea"  = { image = "gitea/gitea", network = "devops", ports = [{ internal = 3000, external = 4000 }] }
  "apache" = { image = "httpd",       network = "web",    ports = [{ internal = 80,   external = 4001 }] }
}
vms = {
  "victoria-win11"   = { os = "win11",   rdp_port = 4002, viewer_port = 4003 }
  "victoria-win2025" = { os = "win2025", rdp_port = 4004, viewer_port = 4006 }
}
```

## Lesson 2 – Terraform State & Backend Configuration
 
The first major issue: after a successful apply, the next pipeline run acted like nothing had been provisioned before. Terraform was defaulting to a workspace-local `terraform.tfstate` that disappears when the runner's checkout directory is wiped.
 
The fix is a persistent `backend "local"` block pointing to a stable path on the lab host:
 
```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
 
  backend "local" {
    path = "/home/victoria-adm/cicd-enterprise-build.tfstate"
  }
}
```

## Troubleshooting

After editing in nano, I accidentally placed the backend block outside of the brace of `terraform{}`. Terraform tri4ed to parse every resource block as being inside `terraform{}. Fixed with a Python one-liner to rewrite the header cleaner.

## Lesson 3 – Two-Lane Pipeline (check + deploy)
 
The pipeline uses two separate jobs to keep VM operations off GitHub's shared runners:
 
```
Push / PR
    │
    ▼
┌──────────────────────────────┐
│  check  (ubuntu-latest)      │
│  fmt → validate → plan       │
│  → policy check              │
└──────────────┬───────────────┘
               │  needs: check
               │  if: workflow_dispatch only
               ▼
┌──────────────────────────────┐
│  deploy  (self-hosted local) │
│  init → cleanup → apply      │
│  → smoke tests               │
└──────────────────────────────┘
```
 
**check** runs on `ubuntu-latest` for every push and PR, it's fast and free.  
**deploy** runs on the self-hosted runner (label: `local`) and only triggers on `workflow_dispatch`, making it a manual gate.
 
The check job needs a different backend path since GitHub's machines don't have `/home/victoria-adm/`. I overrode it with `-backend-config`:
 
```yaml
- name: Initialize
  run: terraform init -input=false -backend-config="path=cicd-enterprise-build.tfstate"
```
 
This gives the check runner a throwaway relative-path state file, while deploy uses the persistent absolute path.
 
Full workflow file:
 
```yaml
name: Enterprise Build CI (Dockur)
on:
  push:
    branches: [cicd-enterprise]
  pull_request:
    branches: [cicd-enterprise]
  workflow_dispatch:
 
env:
  TF_VAR_student_name: "victoria"
 
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: hashicorp/setup-terraform@v4
        with: { terraform_version: "1.17.0", terraform_wrapper: false }
      - name: Check formatting
        run: terraform fmt -check -recursive
      - name: Initialize
        run: terraform init -input=false -backend-config="path=cicd-enterprise-build.tfstate"
      - name: Validate configuration
        run: terraform validate -no-color
      - name: Plan
        run: |
          terraform plan -out=tfplan -input=false -no-color
          terraform show -json tfplan > plan.json
      - name: Policy check
        run: bash policies/check-plan.sh plan.json service-images.yaml
 
  deploy:
    runs-on: [self-hosted, local]
    needs: check
    if: github.event_name == 'workflow_dispatch'
    steps:
      - uses: actions/checkout@v7
      - uses: hashicorp/setup-terraform@v4
        with: { terraform_version: "1.17.0", terraform_wrapper: false }
      - name: Initialize
        run: terraform init -input=false
      - name: Clean stuck containers
        run: |
          docker rm -f victoria-win2025 2>/dev/null || true
          sleep 2
      - name: Apply
        run: terraform apply -auto-approve -input=false -no-color
      - name: Smoke tests
        run: bash tests/smoke.sh victoria
```


## Lesson 4 – Error Ladder & Debugging
 
This lesson was about intentionally breaking the pipeline at different stages and reading the logs. Most of my red runs came from real problems rather than intentional sabotage.
 
### Error 1: State lock / permission denied
 
```
Error acquiring the state lock
│ mkdir /home/victoria-adm: permission denied
```
 
The check job was trying to use the absolute backend path. Fixed with `-backend-config` override (see Lesson 3).
 
### Error 2: Port already allocated
 
```
Bind for 0.0.0.0:4005 failed: port is already allocated
```
 
A failed apply left `victoria-win2025` in "Created" state (port allocated but container not running). The next run tried to start the same container and hit the already-bound port.
 
Diagnosed with:
 
```bash
sudo ss -tulnp | grep 4005
```

The shared host had a lot of docker-proxy processes from other students, and only touched the containers with my own name.

**Fix:**
1. Changed `victoria-win2025` viewer_port from 4005 → 4006 in `terraform.tfvars`
2. Added pre-apply cleanup step to remove stuck containers
3. Removed the stale resource from Terraform state:
 
```bash
terraform state rm 'docker_container.windows["victoria-win2025"]'
```
 
```yaml
- name: Clean stuck containers
  run: |
    docker rm -f victoria-win2025 2>/dev/null || true
    sleep 2
```
 
After all three fixes the pipeline went green. Run **47003276496** was the first fully successful end-to-end run.

<img width="1059" height="463" alt="image" src="https://github.com/user-attachments/assets/3e400221-a6f4-452b-b452-eabd9614ce3b" />

## Lesson 5 – Gated Apply & Smoke Tests
 
The deploy job only fires on `workflow_dispatch` , this is the gated apply pattern. The check job runs automatically on every push and PR, but the actual apply requires a manual trigger from the GitHub Actions UI.
 
After apply completes, the smoke test script verifies the infrastructure is reachable:
 
```bash
bash tests/smoke.sh victoria
```
 
It checks:
 
| Service | Port | Test |
|---|---|---|
| apache | 4001 | HTTP 200 response |
| gitea | 4000 | API reachable |
| victoria-win11 | 4002 | RDP banner grab |
| victoria-win2025 | 4004 | RDP banner grab |

<img width="891" height="234" alt="image" src="https://github.com/user-attachments/assets/5c155ae7-a600-4d74-8ab2-750d766be89d" />

## Lesson 6 – PR Flow
 
For this lesson I created a feature branch, opened a PR against `cicd-enterprise`, and confirmed GitHub automatically ran the check job:
 
```bash
git checkout -b feature/lesson6-pr-test
# make a small change
git add -A && git commit -m "lesson 6: PR flow test"
git push -u origin feature/lesson6-pr-test
gh pr create --title "Lesson 6: PR flow test" --body "Testing CI gate on PR" --base cicd-enterprise
```
 
GitHub showed **2/2 checks passed** on the PR before merge. Merged with:
 
```bash
gh pr merge 1 --merge --delete-branch
```
 
This confirmed the check gate fires automatically on every PR, no manual step needed. The merge commit itself also triggered the check job one more time on `cicd-enterprise`.
 

# Lesson 7 – Deliverables & Reflection
 
### Deliverables
 
| # | Deliverable | Link |
|---|---|---|
| 1 | GitHub repo (branch: cicd-enterprise) | https://github.com/VBychkov-boop/victoria-cicd-enterprise |
| 2 | Broken-config run (Apply failure — port conflict) | https://github.com/VBychkov-boop/victoria-cicd-enterprise/actions/runs/47002660066 |
| 3 | Red run from error ladder | https://github.com/VBychkov-boop/victoria-cicd-enterprise/actions/runs/47001639891 |
| 4 | Final green run (all stages + smoke tests) | https://github.com/VBychkov-boop/victoria-cicd-enterprise/actions/runs/47003276496 |
 
### Reflection

For the sabotage test, I found out about a port conflict by ass8igning `victoria-win2025` a viewer_port already held by a stale Docker proxy process from a previous failed run. The pipeline apply stage caught it when the run didn't work and came back with "Port is already allocated". The fi needed to things: changing the port in terraform.tfvars, and adding a pre-apply cleanup step to remove any leftover contsainers.