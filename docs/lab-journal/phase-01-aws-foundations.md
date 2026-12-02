# Phase 1 — AWS Foundations and Engineering Environment

**Date:** December 2, 2026  
**Status:** Technical assessment passed  
**Project:** AWS Cloud Engineering Lab

## 1. Objectives

- Establish a secure AWS learning environment.
- Implement cost-monitoring safeguards.
- Configure secure programmatic access to AWS.
- Install and configure Terraform.
- Verify Terraform integration with AWS without provisioning infrastructure.

## 2. AWS Account Configuration

| Property | Value |
|---|---|
| Account plan | Free |
| Initial promotional credits | $100 |
| Out-of-pocket budget | $0 |
| Estimated plan expiration | June 3, 2027 |
| Primary region | eu-north-1 (Stockholm) |
| Authentication | Google sign-in |
| Google two-step verification | Enabled |
| IAM role observed | AccountFullAccessRole |

## 3. Cost Management

A monthly AWS cost budget was configured with the following settings:

- Monthly budget: $20.
- Budget period: December 2026 to April 2027.
- Alert thresholds: $5, $10, $15 and $20.
- Notification channel: Email.
- Budget metric: Unblended costs.

### Cost Control Policy

- Maintain a zero-dollar out-of-pocket budget.
- Remain on the AWS Free account plan.
- Review infrastructure costs before provisioning.
- Avoid unnecessary always-on infrastructure.
- Destroy temporary resources after completing exercises.
- Aim to preserve at least $20 in promotional credits as a reserve.
- Monitor remaining credits directly.

### Key Lesson

AWS Budgets monitors resource costs and sends alerts when configured thresholds are reached. It does not automatically prevent further resource consumption.

Promotional credits offset eligible AWS resource charges.

## 4. Engineering Environment

| Tool | Version |
|---|---|
| Operating environment | WSL 2 Ubuntu 24 |
| CPU architecture | x86_64 |
| AWS CLI | 2.43.1 |
| Terraform | 1.17.3 |

AWS CLI was installed using the official AWS installer.

Terraform was installed using HashiCorp's official APT repository.

## 5. AWS CLI Authentication

A named AWS CLI profile called `cloud-lab` was configured using temporary login credentials.

### Authentication Command

`aws login --profile cloud-lab`

### Verification Commands

`aws sts get-caller-identity --profile cloud-lab`

`aws configure list --profile cloud-lab`

### Verification Results

- Authentication successful.
- Credential source: login.
- Identity type: assumed IAM role.
- Default region: eu-north-1.
- Configuration location: ~/.aws/config.
- No permanent access keys were manually configured.

### Key Lessons

Authentication establishes whether a principal is who they claim to be.

Authorization determines whether a principal has permission to perform an action.

Temporary credentials expire automatically, reducing the period during which compromised credentials can be misused.

Named profiles separate AWS account and environment configurations.

## 6. Terraform Configuration

Terraform was configured using the HashiCorp AWS provider with the existing cloud-lab profile.

The configuration included:

- A required_providers block.
- An AWS provider configuration.
- An aws_caller_identity data source.
- An output exposing the caller ARN.

### Verification Commands

`terraform init`

`terraform validate`

`terraform plan`

### Verification Results

Terraform successfully communicated with AWS STS and retrieved the authenticated caller identity.

The execution plan proposed an output change without creating any AWS infrastructure.

Terraform apply was not executed.

## 7. Troubleshooting Journal

### Issue 1: Root MFA settings unavailable

The traditional root MFA configuration was not visible in the newer AWS account experience.

Resolution:

- Identified Google-based authentication.
- Confirmed that Google two-step verification was enabled.
- Verified the assumed IAM role through AWS STS.

### Issue 2: AWS CLI not installed

The aws command was initially unavailable in WSL Ubuntu.

Resolution:

- Installed AWS CLI v2 using the official AWS installer.
- Verified the installation using aws --version.

### Issue 3: Terraform not installed

The terraform command was initially unavailable.

Resolution:

- Configured HashiCorp's official APT repository.
- Installed Terraform.
- Verified the installation using terraform version.

### Issue 4: Inconsistent dependency lock file

Terraform reported that the AWS provider was required but no provider version had been selected.

Resolution:

- Executed terraform init.
- Initialized the provider dependency.
- Updated the dependency lock file.
- Successfully executed terraform plan.

Lesson:

Declaring provider dependencies does not automatically install them. Terraform initialization resolves and installs the required dependencies.

## 8. Terraform Lessons Learned

- Providers allow Terraform to interact with external systems through APIs.
- required_providers declares provider dependencies.
- A provider block configures a provider.
- Data sources retrieve information from external systems.
- Resource blocks declare infrastructure Terraform should manage.
- Terraform supports multiple providers and multi-cloud architectures.
- terraform init initializes the working directory and installs dependencies.
- The dependency lock file records selected provider versions and checksums.
- terraform plan determines proposed infrastructure changes without applying them.
- Terraform can reuse temporary AWS credentials through a named CLI profile.

## 9. Assessment Results

| Assessment | Score |
|---|---|
| Billing and cost controls | 2/2 |
| AWS CLI and authentication | 4/4 |
| Terraform fundamentals | 6/6 |
| Total | 12/12 |

## 10. Outstanding Risks and Limitations

- Explicit exclusion of promotional credits from the budget calculation was not verified.
- Remaining promotional credits must therefore be monitored directly.
- The Free account plan has a limited lifetime and credit balance.
- Budget alerts are not hard spending limits.
- The exact permissions of AccountFullAccessRole have not been inspected.
- AWS-specific MFA controls beyond Google two-step verification have not been independently verified.
- Actual billing and remaining credits should be reviewed before provisioning infrastructure.

## 11. Phase 1 Conclusion

The AWS engineering environment has been established successfully. AWS CLI and Terraform authentication have been verified without provisioning cloud infrastructure.

The next phase will focus on Infrastructure as Code, Terraform state, resource lifecycle management and AWS networking.

## 12. Completion Checklist

- [x] Understand
- [x] Implement
- [x] Verify
- [ ] Document and commit to Git
