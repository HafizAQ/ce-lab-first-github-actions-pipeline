# Lab M5.01 — First GitHub Actions Pipeline

## Solution Summary

This repository demonstrates a complete continuous integration pipeline for Terraform using GitHub Actions. The pipeline automatically checks Terraform formatting, initializes the working directory without a backend, validates the configuration, and generates an execution plan whenever code is pushed or a pull request targets the main branch.

**Completed repository:**
[github.com/HafizAQ/ce-lab-first-github-actions-pipeline](https://github.com/HafizAQ/ce-lab-first-github-actions-pipeline)

## Learning Objectives Completed

- Created a GitHub Actions workflow from scratch.
- Configured workflow triggers for `push` and `pull_request` events.
- Automated `terraform fmt`, `terraform init`, `terraform validate`, and `terraform plan`.
- Configured AWS credentials as encrypted GitHub Actions secrets.
- Created a feature branch and opened a pull request.
- Confirmed that the workflow completed successfully and displayed a green status check.

---

## 1. Project Structure

The lab directory and workflow folder were created with the following commands:

```bash
mkdir -p ~/ce-labs/m5-01-pipeline/.github/workflows
cd ~/ce-labs/m5-01-pipeline

touch main.tf variables.tf outputs.tf .gitignore
```

The final project structure was:

```text
m5-01-pipeline/
├── .github/
│   └── workflows/
│       └── ci.yml
├── .gitignore
├── main.tf
├── outputs.tf
└── variables.tf
└── SOLUTION.md
└── screenshots
```

The `.gitignore` file prevents Terraform-generated files, local state, plans, and downloaded providers from being committed:

```gitignore
.terraform/
*.tfstate
*.tfstate.backup
*.tfplan
.terraform.lock.hcl
```

### Evidence

![Project structure and .gitignore](/home/hquddus/Ironhack/Week5/LM5_01/m5-01-pipeline/screenshots/01-create-the-project-structure.png)

---

## 2. Terraform Configuration

### `main.tf`

The Terraform configuration defines the required Terraform version, AWS provider, S3 bucket, versioning, encryption, public access protection, and a random suffix for globally unique bucket naming.

```hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

resource "aws_s3_bucket" "app_assets" {
  bucket = "${var.project_name}-${var.environment}-assets-${random_id.suffix.hex}"

  tags = {
    Name        = "${var.project_name}-assets"
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}

resource "random_id" "suffix" {
  byte_length = 4
}

resource "aws_s3_bucket_versioning" "app_assets" {
  bucket = aws_s3_bucket.app_assets.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "app_assets" {
  bucket = aws_s3_bucket.app_assets.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "app_assets" {
  bucket = aws_s3_bucket.app_assets.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

### `variables.tf`

```hcl
variable "project_name" {
  description = "Project name used in resource naming"
  type        = string
  default     = "ci-lab"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}

variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}
```

### `outputs.tf`

```hcl
output "bucket_name" {
  description = "Name of the S3 bucket"
  value       = aws_s3_bucket.app_assets.id
}

output "bucket_arn" {
  description = "ARN of the S3 bucket"
  value       = aws_s3_bucket.app_assets.arn
}
```

### Configuration Explanation

- `required_version` ensures that a compatible Terraform release is used.
- The AWS provider is constrained to the `5.x` release family.
- The S3 bucket name combines project, environment, and random values to reduce naming conflicts.
- S3 versioning protects previous object versions.
- Server-side encryption uses AWS KMS.
- The public access block prevents accidental public exposure.
- Outputs display the bucket name and ARN after deployment.

### Evidence

![Terraform configuration](/home/hquddus/Ironhack/Week5/LM5_01/m5-01-pipeline/screenshots/02-written-the-terraform-configuration.png)

---

## 3. GitHub Actions Workflow

The workflow was created at:

```text
.github/workflows/ci.yml
```

### Workflow Configuration

```yaml
name: Terraform CI

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  terraform-ci:
    name: Terraform Checks
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.13.1

      - name: Terraform Format Check
        run: terraform fmt -check -recursive
        continue-on-error: false

      - name: Terraform Init
        run: terraform init -backend=false

      - name: Terraform Validate
        run: terraform validate

      - name: Terraform Plan
        run: terraform plan -input=false -no-color
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          AWS_DEFAULT_REGION: us-east-1
```

### Pipeline Step Explanation

| Step               | Purpose                                                                    |
| ------------------ | -------------------------------------------------------------------------- |
| Checkout code      | Downloads the repository contents to the GitHub-hosted runner.             |
| Setup Terraform    | Installs the specified Terraform version.                                  |
| Format Check       | Fails the workflow when Terraform files are not correctly formatted.       |
| Terraform Init     | Downloads providers while disabling backend initialization for CI.         |
| Terraform Validate | Checks the syntax and internal consistency of the Terraform configuration. |
| Terraform Plan     | Creates a non-interactive execution plan using repository secrets.         |

The workflow has read-only repository content permissions and does not run `terraform apply`, so the CI job verifies proposed infrastructure changes without deploying them.

### Evidence

![GitHub Actions workflow](/home/hquddus/Ironhack/Week5/LM5_01/m5-01-pipeline/screenshots/03-created-the-github-actions-workflow.png)

---

## 4. Git Repository Initialization and Initial Push

The project was initialized as a Git repository and committed:

```bash
cd ~/ce-labs/m5-01-pipeline

git init
git add .
git commit -m "Initial commit: S3 bucket config with CI workflow"
```

A public GitHub repository was then created and the local source was pushed:

```bash
gh repo create ce-lab-first-github-actions-pipeline \
  --public \
  --source=. \
  --push
```

The GitHub CLI created the remote repository, added the `origin` remote, and pushed the initial branch successfully.

### Evidence

![Repository initialization and push](/home/hquddus/Ironhack/Week5/LM5_01/m5-01-pipeline/screenshots/04-initialized-git-repository-and-push.png)

---

## 5. Repository Secrets

AWS credentials were stored as encrypted GitHub Actions secrets:

```bash
gh secret set AWS_ACCESS_KEY_ID --body "$AWS_ACCESS_KEY_ID"
gh secret set AWS_SECRET_ACCESS_KEY --body "$AWS_SECRET_ACCESS_KEY"
```

The command output confirmed that both secrets were added to the repository:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

The actual secret values were not committed to source control and were not written directly into `ci.yml`.

### Security Note

The screenshots have the credential values redacted. AWS keys should never be placed in Terraform files, workflow files, commits, screenshots, or documentation.

### Evidence

![Configured repository secrets](/home/hquddus/Ironhack/Week5/LM5_01/m5-01-pipeline/screenshots/05-configured-repository-secrets.png)

---

## 6. Feature Branch and Pull Request

A feature branch was created to test the pull-request workflow:

```bash
git checkout -b feature/add-bucket-lifecycle
```

The following lifecycle configuration was added to `main.tf`:

```hcl
resource "aws_s3_bucket_lifecycle_configuration" "app_assets" {
  bucket = aws_s3_bucket.app_assets.id

  rule {
    id     = "expire-old-versions"
    status = "Enabled"

    noncurrent_version_expiration {
      noncurrent_days = 90
    }

    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }

    transition {
      days          = 60
      storage_class = "GLACIER"
    }
  }
}
```

The change was committed and pushed:

```bash
git add .
git commit -m "Add lifecycle rule for cost optimization"
git push -u origin feature/add-bucket-lifecycle
```

A pull request was opened using GitHub CLI:

```bash
gh pr create \
  --title "Add S3 lifecycle rule" \
  --body "Adds a lifecycle policy to transition objects to cheaper storage classes and expire old versions after 90 days."
```

The pull request was successfully created as PR `#1`.

### Lifecycle Rule Purpose

- Moves objects to `STANDARD_IA` after 30 days.
- Moves objects to `GLACIER` after 60 days.
- Deletes noncurrent object versions after 90 days.
- Demonstrates a practical cost-optimization change through a feature branch.

### Evidence

![Feature branch and pull request](/home/hquddus/Ironhack/Week5/LM5_01/m5-01-pipeline/screenshots/06-create-a-feature-branch-and-open-a-pull-request.png)

---

## 7. Workflow Verification

The GitHub Actions page shows the `Terraform CI` workflow running the `Terraform Checks` job.

The captured workflow result confirms:

- Workflow status: **Success**
- Trigger: **Push**
- Job: **Terraform Checks**
- Pull request: **Merged**
- Result: **Green check**
- Total workflow duration shown: **17 seconds**
- Terraform job duration shown: **14 seconds**

This verifies that the repository successfully executed the CI pipeline and met the core lab requirements.

### Evidence

![Successful GitHub Actions workflow](/home/hquddus/Ironhack/Week5/LM5_01/m5-01-pipeline/screenshots/07-observe-the-workflow-in-the-action-tab.png)

---

## 8. Success Criteria Verification

| Requirement                     | Result | Evidence                                          |
| ------------------------------- | -----: | ------------------------------------------------- |
| Workflow triggers on push       | Passed | Successful run shown in Actions                   |
| Workflow supports pull requests | Passed | `pull_request` trigger is defined in `ci.yml` |
| `terraform fmt -check` passes | Passed | Terraform Checks job completed successfully       |
| `terraform validate` passes   | Passed | Terraform Checks job completed successfully       |
| `terraform plan` completes    | Passed | Terraform Checks job completed successfully       |
| Feature branch created          | Passed | `feature/add-bucket-lifecycle` pushed to GitHub |
| Pull request opened             | Passed | PR`#1` created                                  |
| PR displays successful check    | Passed | Merged PR and green workflow status shown         |
| AWS secrets configured          | Passed | GitHub CLI confirmed both Actions secrets         |

---

## 9. Important Observation

The Actions page displays one non-blocking annotation related to a Node.js runtime deprecation for one or more referenced GitHub Actions. The workflow itself still completed successfully. This annotation is separate from the Terraform checks and did not cause the job to fail.

The screenshots also show the initial local branch as `master`, while the completed repository workflow is displayed on `main`. The final workflow configuration correctly targets `main`, as required by the lab.

---

## 10. Final Outcome

The lab was completed successfully. The repository now contains:

- A secure S3 bucket configuration managed with Terraform.
- Versioning, KMS encryption, and public access protection.
- A lifecycle policy for storage-cost optimization.
- A GitHub Actions workflow for automated Terraform CI.
- Encrypted AWS credentials stored as GitHub Actions secrets.
- A tested feature-branch and pull-request workflow.
- A successful green pipeline result in GitHub Actions.

The implementation ensures that formatting, validation, and planning checks are performed automatically before infrastructure changes are accepted into the main branch.
