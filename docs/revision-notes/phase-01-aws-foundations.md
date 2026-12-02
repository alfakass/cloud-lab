# Phase 1 — AWS Foundations and Terraform Fundamentals

## 1. AWS Billing and Cost Management

### AWS Free account plan

The AWS Free account plan allows eligible users to explore supported AWS services using promotional credits within the plan's limitations.

Promotional credits have a limited lifetime and balance.

### AWS Promotional Credits

Promotional credits offset eligible charges incurred through AWS resource consumption.

Resources can still incur charges even when those charges are covered by credits.

### AWS Budgets

AWS Budgets allows users to monitor costs and receive notifications when configured thresholds are reached.

A budget is not a hard spending limit. Budget notifications may also be delayed.

### Unblended Costs

Unblended costs represent AWS charges calculated using individual usage rates without averaging rates across consolidated billing accounts.

Whether credits and other adjustments are included depends on the budget configuration.

### Cost Management Best Practices

- Estimate costs before provisioning resources.
- Monitor remaining promotional credits.
- Configure multiple budget alert thresholds.
- Destroy unused resources.
- Avoid unnecessary always-on infrastructure.
- Understand the pricing model of each AWS service.

## 2. Identity and Access Management

### Principal

A principal is an identity or entity that can make requests to AWS.

Examples include IAM users, assumed roles and AWS services.

### Authentication

Authentication verifies whether a principal is who they claim to be.

It answers the question: Who are you?

### Authorization

Authorization determines whether an authenticated principal has permission to perform a particular action on a resource.

It answers the question: What are you allowed to do?

### IAM User

An IAM user is an identity within an AWS account that can be granted permissions and configured with long-term credentials.

### IAM Role

An IAM role is an AWS identity with associated permissions that can be assumed by trusted principals.

Unlike IAM users, roles do not have permanent credentials of their own.

### Role Assumption

Role assumption is the process through which an authorized principal obtains temporary credentials associated with an IAM role.

The resulting role session operates within its effective permissions.

### AWS Security Token Service (STS)

AWS STS is a service that provides temporary security credentials.

Temporary credentials consist of:

- Access key ID.
- Secret access key.
- Session token.
- Expiration time.

### Long-term vs Temporary Credentials

| Long-term credentials | Temporary credentials |
|---|---|
| Generally remain valid until disabled, deleted or rotated | Expire automatically |
| Require deliberate rotation | Can be renewed through authentication workflows |
| Potentially longer exposure when compromised | Time-limited exposure |
| Commonly associated with IAM users | Commonly associated with assumed roles |

Temporary credentials are generally preferred because they reduce the exposure period of compromised credentials.

However, they can still be misused while valid.

### Multi-Factor Authentication (MFA)

MFA requires multiple authentication factors to verify an identity.

It provides additional protection when one authentication factor is compromised.

### Principle of Least Privilege

A principal should receive only the permissions necessary to perform its required responsibilities.

Authentication alone does not grant unrestricted access to AWS resources.

## 3. AWS CLI

### Definition

The AWS Command Line Interface is a tool that enables users to interact with AWS services through terminal commands.

The CLI translates commands into requests to AWS service APIs.

### AWS CLI Profiles

A profile is a named collection of AWS configuration and credential-source settings.

Profiles allow users to work with different accounts, roles, regions and environments without repeatedly changing their configuration.

### Configuration Files

`~/.aws/config`

Stores configuration settings such as regions, output formats and authentication configuration.

`~/.aws/credentials`

Can store shared AWS access key credentials.

Not every authentication method requires a credentials file.

### Important Commands

| Command | Purpose |
|---|---|
| `aws --version` | Verify CLI installation |
| `aws login --profile cloud-lab` | Authenticate using the supported login workflow |
| `aws configure list --profile cloud-lab` | Inspect active configuration and credential sources |
| `aws sts get-caller-identity --profile cloud-lab` | Identify the active AWS principal |

### Amazon Resource Name (ARN)

An ARN uniquely identifies an AWS resource or identity.

General structure:

`arn:partition:service:region:account-id:resource`

Some ARN fields may be empty depending on the service and resource type.

Example of an assumed-role ARN:

`arn:aws:sts::123456789012:assumed-role/ExampleRole/SessionName`

The assumed-role portion indicates that the principal is operating through a role session.

## 4. Infrastructure as Code (IaC)

### Definition

Infrastructure as Code is the practice of defining and managing infrastructure through machine-readable configuration files or code.

### Benefits

- Repeatability.
- Version control.
- Automation.
- Consistency across environments.
- Infrastructure change reviews.
- Reduced manual configuration errors.

Infrastructure configuration can be reviewed and versioned similarly to application source code.

## 5. Terraform Fundamentals

### Definition

Terraform is an Infrastructure as Code tool that enables users to define and manage infrastructure through configuration files.

Terraform primarily uses HashiCorp Configuration Language (HCL).

### Terraform Core

Terraform Core is responsible for:

- Processing configuration files.
- Managing state.
- Constructing dependency graphs.
- Generating execution plans.
- Coordinating operations through providers.

### Terraform Providers

Providers are plugins that enable Terraform to interact with external systems through their APIs.

Examples include AWS, Azure, Google Cloud, Kubernetes and GitHub providers.

Terraform can use multiple providers within a single configuration.

### Required Providers Block

Declares provider dependencies, including their source addresses and version constraints.

Example:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.23"
    }
  }
}
```

The source identifies where Terraform obtains the provider.

The version constraint determines which provider versions are acceptable.

The constraint `~> 6.23` permits versions from 6.23 up to, but not including, 7.0.

### Provider Block

Configures how Terraform interacts with a particular provider.

```hcl
provider "aws" {
  region  = "eu-north-1"
  profile = "cloud-lab"
}
```

The required_providers block declares the dependency, while the provider block configures its usage.

### Resource Block

Declares an infrastructure resource that Terraform should manage.

```hcl
resource "aws_vpc" "lab" {
  cidr_block = "10.0.0.0/16"
}
```

Depending on the configuration, state and actual infrastructure, Terraform may create, update, replace, destroy or leave a resource unchanged.

### Data Source Block

Retrieves information from an external system without declaring ownership of the queried infrastructure.

```hcl
data "aws_caller_identity" "current" {}
```

### Output Block

Exposes values from a Terraform configuration.

```hcl
output "caller_arn" {
  value = data.aws_caller_identity.current.arn
}
```

### Resource vs Data Source

| Resource | Data source |
|---|---|
| Manages infrastructure lifecycle | Retrieves information |
| Declares desired resource configuration | Queries an external system |
| Can create, update or destroy infrastructure | Generally performs read operations |

## 6. Terraform Workflow

### Terraform Init

Initializes a Terraform working directory.

Responsibilities include:

- Initializing the backend.
- Downloading required providers.
- Downloading referenced modules.
- Creating or updating the provider dependency lock file.

### Terraform Validate

Checks whether the configuration is syntactically valid and internally consistent.

It does not guarantee that infrastructure can be successfully provisioned.

### Terraform Plan

Generates an execution plan describing the proposed changes required to achieve the desired state.

Terraform may communicate with external systems to retrieve current infrastructure information.

It does not apply the proposed infrastructure changes.

### Terraform Apply

Executes the proposed infrastructure changes and updates Terraform state.

This operation can provision chargeable cloud resources.

### Terraform Destroy

Plans and, upon approval, destroys infrastructure managed by the current Terraform configuration and state.

It does not automatically remove every resource in an AWS account.

## 7. Terraform Dependency Management

### Dependency Lock File

The `.terraform.lock.hcl` file records selected provider versions and package checksums.

It helps ensure consistent provider version selection across developers, machines and CI/CD pipelines.

Checksums help verify provider package integrity.

It is conceptually similar to package-lock.json in Node.js projects.

The lock file tracks providers, not remote module versions.

It should generally be committed to version control.

### Terraform Working Directory

The `.terraform/` directory contains locally downloaded providers, modules and initialization-related information.

It should generally not be committed to Git.

## 8. Terraform State — Introduction

Terraform state records information about infrastructure managed by Terraform.

It establishes a relationship between Terraform resource addresses and actual infrastructure resources.

Terraform uses configuration, state and provider information to determine necessary infrastructure changes.

State files may contain sensitive information and should be protected.

State management will be explored in greater depth during Phase 2.

## 9. Terraform Authentication with AWS

Terraform's AWS provider can obtain credentials through supported credential sources, including AWS CLI profiles.

Our configuration references the cloud-lab profile, which uses temporary login credentials.

This avoids hardcoding AWS access keys into Terraform configuration files.

### Authentication Flow

1. The user authenticates through the AWS CLI login workflow.
2. Temporary AWS credentials become available through the named profile.
3. Terraform initializes the AWS provider.
4. The provider resolves credentials from the configured profile.
5. The provider sends authenticated requests to AWS APIs.
6. AWS evaluates the principal's permissions before authorizing requests.

## 10. Security and Version Control

### Files to Commit

- Terraform configuration files.
- Provider dependency lock file.
- Documentation.
- Non-sensitive example configuration files.

### Files to Protect or Exclude

- Terraform state files.
- Downloaded provider binaries.
- Saved execution plans.
- Files containing credentials or secrets.
- Sensitive variable files.

Never hardcode AWS credentials in Terraform configuration or commit credentials to Git.

## 11. Quick Revision Questions

1. What is the difference between authentication and authorization?
2. Why are temporary credentials preferred over long-term credentials?
3. What is the difference between an IAM user and an IAM role?
4. What is the purpose of AWS STS?
5. What is an AWS CLI profile?
6. Does AWS Budgets prevent further resource consumption?
7. What is the difference between promotional credits and actual resource charges?
8. Why does Terraform require providers when interacting with AWS?
9. What is the difference between required_providers and provider blocks?
10. What is the difference between a resource and a data source?
11. What happens during terraform init?
12. What is the purpose of the Terraform dependency lock file?
13. Does terraform plan communicate with AWS?
14. What is the difference between terraform plan and terraform apply?
15. Why should Terraform state files be protected?
16. How can Terraform authenticate with AWS without hardcoded credentials?

## 12. Key Mental Models

- Authentication: Who are you?
- Authorization: What can you do?
- IAM role: An assumable identity with permissions.
- STS: Temporary security credentials.
- AWS profile: Named configuration and authentication settings.
- AWS Budget: A monitoring mechanism, not a spending cap.
- Terraform Core: The infrastructure orchestration engine.
- Provider: The bridge between Terraform and an external system.
- Resource: Infrastructure Terraform manages.
- Data source: Information Terraform retrieves.
- Configuration: What we want.
- State: Terraform's record of managed infrastructure.
- Plan: What Terraform proposes to change.
- Apply: Execute the proposed changes.
- Lock file: Consistent provider dependency selection.
