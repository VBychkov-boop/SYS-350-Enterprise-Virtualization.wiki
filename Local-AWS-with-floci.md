# Module 8 Enrichment – Local AWS with floci

Run real AWS services locally using Terraform and floci with no AWS account required.

---

# Setup

Create a dedicated directory for the lab and move into it.

```bash
mkdir -p ~/enterprise-build/floci-lab
cd ~/enterprise-build/floci-lab
```

---

# Lesson 2 – Installing floci

floci runs as a single Docker container. Create the Compose file:

```yaml
# docker-compose.yml
services:
  floci:
    image: floci/floci:latest
    ports:
      - "4566:4566"
      - "7001:7001"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - FLOCI_SERVICES_UI_ENABLED=false
```

Start it:

```bash
docker compose up -d
```

Verify it is running:

```bash
curl http://localhost:4566/_floci/health
```

<img width="1911" height="228" alt="image" src="https://github.com/user-attachments/assets/72568d71-7b2d-42c5-b38d-aaa11e9baeee" />


A healthy response returns a large JSON object with every AWS service reporting `"running"`. Port `4566` handles all AWS API calls. Port `7001` is mapped so the RDS database created in Lesson 7 is reachable from the host. The Docker socket mount is required so Lambda and RDS can launch their own containers.

---

# Lesson 3 – Terraform Provider Configuration

Create `main.tf` with the provider block that points the AWS provider at floci instead of real AWS:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"

  endpoints {
    s3       = "http://localhost:4566"
    dynamodb = "http://localhost:4566"
    lambda   = "http://localhost:4566"
    iam      = "http://localhost:4566"
    ec2      = "http://localhost:4566"
    rds      = "http://localhost:4566"
  }

  access_key = "test"
  secret_key = "test"

  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true

  s3_use_path_style = true
}
```

Run `terraform init` to download the AWS provider plugin:

```bash
terraform init
```



A successful run reports `Terraform has been successfully initialized!`

<img width="760" height="257" alt="image" src="https://github.com/user-attachments/assets/7b290b4c-ddf8-44f7-b722-73e66da9ae38" />


`s3_use_path_style = true` is required. Without it Terraform tries to resolve bucket names as DNS hostnames, which do not exist locally. The three `skip_*` flags prevent the provider from validating credentials against real AWS.

---

# Lesson 4 – S3 Static Website

## Create the site files

Create a `site/` directory next to `main.tf` and write two HTML files into it:

```bash
mkdir -p site

site/index.html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>SYS-350 Course Site</title></head>
<body>
  <h1>Hello from S3!</h1>
  <p>This file lives on disk and is uploaded by Terraform.</p>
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

## Append resources to main.tf

```hcl
resource "aws_s3_bucket" "website" {
  bucket = "my-course-website"
}

resource "aws_s3_bucket_versioning" "website" {
  bucket = aws_s3_bucket.website.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_website_configuration" "website" {
  bucket = aws_s3_bucket.website.id
  index_document { suffix = "index.html" }
  error_document { key    = "error.html" }
}

resource "aws_s3_object" "index" {
  bucket       = aws_s3_bucket.website.id
  key          = "index.html"
  source       = "${path.module}/site/index.html"
  source_hash  = filemd5("${path.module}/site/index.html")
  content_type = "text/html"
}

resource "aws_s3_object" "error" {
  bucket       = aws_s3_bucket.website.id
  key          = "error.html"
  source       = "${path.module}/site/error.html"
  source_hash  = filemd5("${path.module}/site/error.html")
  content_type = "text/html"
}
```

Apply:

```bash
terraform apply -auto-approve
```

5 resources are added.

## Verification

```bash
curl http://localhost:4566/my-course-website/index.html
curl http://localhost:4566/my-course-website/error.html
```

Both pages return their HTML content. `source_hash` is the file's MD5 checksum — edit a page and re-apply, and Terraform detects the change and re-uploads only that object.

---

# Lesson 5 – DynamoDB + Lambda

## Package the Lambda function

`zip` is not installed by default on this machine, so install it first:

```bash
sudo apt install zip -y
```

Create the handler and zip it:

```bash
mkdir -p lambda

cat > lambda/lambda_function.py <<'EOF'
def lambda_handler(event, context):
    return {"statusCode": 200, "body": "ok"}
EOF

cd lambda && zip ../lambda.zip lambda_function.py && cd ..
```

The zip must contain a file named `lambda_function.py` with a function named `lambda_handler`, matching the `handler` field in the Terraform resource.

## Append resources to main.tf

```hcl
resource "aws_dynamodb_table" "items" {
  name         = "CourseItems"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}

resource "aws_iam_role" "lambda" {
  name = "lambda-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action    = "sts:AssumeRole"
      Effect    = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
    }]
  })
}

resource "aws_lambda_function" "api" {
  function_name = "items-api"
  role          = aws_iam_role.lambda.arn
  runtime       = "python3.12"
  handler       = "lambda_function.lambda_handler"
  filename      = "${path.module}/lambda.zip"
}
```

Apply:

```bash
terraform apply -auto-approve
```

3 resources are added.

## Verification

```bash
export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1

aws dynamodb list-tables --endpoint-url http://localhost:4566
aws lambda list-functions --endpoint-url http://localhost:4566
```

DynamoDB returns `CourseItems`. Lambda returns the `items-api` function with runtime `python3.12` and state `Active`.

---

# Lesson 6 – EC2 Instances

## Generate a key pair

```bash
ssh-keygen -t ed25519 -f lab-key -N ""
```

This creates `lab-key` (private) and `lab-key.pub` (public). The public half is registered with AWS via `aws_key_pair` and injected into the instance at launch.

## Append resources to main.tf

```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023*-kernel-*-x86_64"]
  }
}

resource "aws_key_pair" "lab" {
  key_name   = "lab-key"
  public_key = file("${path.module}/lab-key.pub")
}

resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Allow HTTP"

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "web" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.web.id]
  key_name               = aws_key_pair.lab.key_name

  tags = { Name = "test-web" }
}
```

Apply:

```bash
terraform apply -auto-approve
```

3 resources are added.

## Verification

```bash
docker ps | grep ec2-i-
```

floci runs each EC2 instance as a real Docker container named `floci-aws-ec2-i-<instance-id>`. SSH is published on port 2200 of the host.

Enter the instance:

```bash
docker exec -it <container-id> sh
cat /etc/os-release | head -2
cat /etc/hostname
```

The instance reports `NAME="Amazon Linux"` and `VERSION="2023"`. The hostname is the container ID. Type `exit` to return.

---

# Lesson 7 – RDS Database

## Append resources to main.tf

```hcl
resource "aws_db_instance" "postgres" {
  identifier        = "student-postgres"
  engine            = "postgres"
  engine_version    = "16.3"
  instance_class    = "db.t3.micro"
  allocated_storage = 20
  db_name           = "appdb"
  username          = "admin"
  password          = "StudentPass123!"
  skip_final_snapshot = true
}

output "db_endpoint" {
  value = aws_db_instance.postgres.endpoint
}
```

Apply:

```bash
terraform apply -auto-approve
```

`CreateDBInstance` returns immediately with status `creating`, matching real AWS. The PostgreSQL container starts in the background. First creation takes 60–90 seconds while the image is pulled.

## Wait for available, then connect

```bash
aws rds describe-db-instances --endpoint-url http://localhost:4566 \
  --query 'DBInstances[0].DBInstanceStatus'
```

Once it reports `"available"`, read the endpoint and connect:

```bash
terraform output db_endpoint
```

Connect using a PostgreSQL client container:

```bash
docker run --rm -it --network host postgres:16-alpine \
  psql "host=127.0.0.1 port=7001 user=admin dbname=appdb password=StudentPass123!"
```

## Run real queries

```sql
CREATE TABLE students (
  id SERIAL PRIMARY KEY,
  name VARCHAR(50),
  enrolled DATE DEFAULT CURRENT_DATE
);

INSERT INTO students (name) VALUES ('Alice'), ('Bob');

SELECT * FROM students;
```

The query returns two rows. This is a real PostgreSQL 16 container — not a mock. Type `\q` to exit.

---

# Lesson 8 – PHP + Apache on EC2

## Append resources to main.tf

```hcl
resource "aws_instance" "php" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.web.id]

  user_data = <<-USERDATA
    #!/bin/bash
    dnf install -y httpd php php-mysqlnd
    cat > /var/www/html/index.php <<'PHP'
    <?php
    echo "<h1>Hello from PHP " . phpversion() . " on Apache</h1>";
    ?>
    PHP
    mkdir -p /run/php-fpm
    /usr/sbin/php-fpm --nodaemonize &
    sleep 1
    sed -i 's/^Listen 80$/Listen 8080/' /etc/httpd/conf/httpd.conf
    /usr/sbin/httpd
    echo "PHP-APP-READY" > /tmp/php-ready
  USERDATA

  tags = { Name = "php-web" }
}
```

Apply:

```bash
terraform apply -auto-approve
```

1 resource is added. Wait about 45 seconds for `user_data` to finish installing packages.

## Why port 8080?

The instance container's port 80 is already bound by floci's instance-metadata proxy (`169.254.169.254`). Apache must listen on 8080 instead. On real AWS the metadata service is not a socket inside the guest, so a real bootstrap script can keep port 80. The `sed` line patches `httpd.conf` before Apache starts.

The container also has no `systemctl` — there is no D-Bus behind it — so services are started with their absolute paths directly.

## Verification

```bash
docker ps | grep ec2-i-
docker exec <php-container-id> cat /tmp/php-ready
docker exec <php-container-id> curl -s http://localhost:8080/
```

The marker file confirms `user_data` finished. Apache returns: