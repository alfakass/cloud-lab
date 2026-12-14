# Phase 2 — Terraform and Infrastructure as Code

## 1. Phase Overview

### Objective

Develop practical expertise in Terraform and Infrastructure as Code by provisioning, managing, verifying and safely modifying AWS infrastructure.

### Learning objectives

- Understand declarative infrastructure management.
- Understand Terraform state and resource identity.
- Manage infrastructure resource lifecycles.
- Perform safe infrastructure refactoring.
- Develop reusable Terraform configurations.
- Understand implicit and explicit dependencies.
- Detect and resolve infrastructure drift.
- Implement AWS networking infrastructure.
- Develop safe infrastructure destruction procedures.

### Lab environment

| Component | Configuration |
|---|---|
| Cloud provider | AWS |
| Account plan | Free |
| AWS region | eu-north-1 |
| AWS CLI profile | cloud-lab |
| Terraform version | 1.17.3 |
| AWS provider constraint | ~> 6.23 |
| Operating system | Ubuntu on WSL2 |
| State backend | Local |
| Terraform directory | infrastructure/terraform |
| Monthly spending objective | $0 out of pocket |

### Safety requirements

- Review execution plans before applying changes.
- Obtain approval before provisioning or modifying infrastructure.
- Avoid unnecessary chargeable resources.
- Never commit credentials or Terraform state files.
- Independently verify infrastructure changes.
- Monitor AWS billing and promotional credit consumption.

---

## 2. Lesson 2.1 — Declarative vs. Imperative Infrastructure Management

### Objective

Understand the fundamental infrastructure management model used by Terraform.

### Concepts covered

- Imperative infrastructure management.
- Declarative infrastructure management.
- Desired state.
- Actual infrastructure state.
- Idempotency.
- Infrastructure convergence.
- Infrastructure reconciliation.

### Key observations

Imperative infrastructure management specifies the individual operations required to achieve an outcome.

Declarative infrastructure management specifies the desired outcome and delegates the determination of required operations to the infrastructure management tool.

Terraform compares configuration, recorded state and actual infrastructure to determine the operations required to achieve the desired state.

Unlike Kubernetes controllers, Terraform does not continuously reconcile infrastructure in the background.

### Assessment

- Questions completed: 3/3.
- Result: Passed.
- Status: Complete.

---

## 3. Lesson 2.2 — Terraform State

### Objective

Understand how Terraform tracks infrastructure and maintains associations between configuration and real-world resources.

### Concepts covered

- Terraform configuration.
- Terraform state.
- Actual infrastructure.
- Resource addresses.
- Provider resource identifiers.
- State refresh.
- State lineage and serial numbers.
- Local and remote state backends.
- State locking.
- Concurrent Terraform operations.
- State recovery.
- Infrastructure import.
- Partial apply failures.
- State security.

### Architecture decision

Use a local state backend during the initial Terraform exercises.

Remote state management and collaboration will be introduced later.

### Rationale

- The lab currently has a single operator.
- Local state simplifies initial learning.
- Additional cloud infrastructure is unnecessary at this stage.

### Key observations

Terraform state maintains the relationship between Terraform resource addresses and actual infrastructure resources.

Terraform does not automatically discover and adopt existing infrastructure when its state is lost.

Restoring a previous state snapshot does not automatically restore the actual infrastructure to its previous condition.

Terraform apply operations are not atomic transactions. Some operations may succeed before another operation fails.

State locking prevents conflicting operations against the same state when supported by the backend.

### Assessment

Result: Passed.

Status: Complete.

---

## 4. Practical Assignment 2.1 — VPC Provisioning and State Management

### Objective

Provision a VPC using Terraform and examine how Terraform tracks and manages the resulting AWS resource.

### Infrastructure requirements

| Property | Value |
|---|---|
| Resource type | AWS VPC |
| Initial Terraform resource name | cloud_lab_vpc |
| Primary CIDR | 10.0.0.0/16 |
| DNS support | Enabled |
| DNS hostnames | Enabled |
| Instance tenancy | Default |

### Tagging requirements

| Tag | Value |
|---|---|
| Name | cloud-lab-vpc |
| Project | cloud-lab |
| Environment | lab |
| ManagedBy | Terraform |

### Initial Terraform configuration

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.23"
    }
  }
}

provider "aws" {
  region  = "eu-north-1"
  profile = "cloud-lab"
}

data "aws_caller_identity" "current" {}

output "caller_arn" {
  value = data.aws_caller_identity.current.arn
}

resource "aws_vpc" "cloud_lab_vpc" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true
  instance_tenancy     = "default"

  tags = {
    Name        = "cloud-lab-vpc"
    Project     = "cloud-lab"
    Environment = "lab"
    ManagedBy   = "Terraform"
  }
}
```

### Issues identified during implementation

#### Issue 1: Incorrect string declaration

Initial configuration:

```hcl
instance_tenancy = default
```

Corrected configuration:

```hcl
instance_tenancy = "default"
```

The tenancy value is a string and must be enclosed in quotation marks.

#### Issue 2: Resource naming convention

The initial Terraform resource name used hyphens.

Although hyphens are permitted, underscores were adopted for consistency with common Terraform naming conventions.

#### Issue 3: Terraform resource name versus AWS resource name

The Terraform resource name and AWS Name tag serve different purposes.

Terraform resource name:

```hcl
cloud_lab_vpc
```

AWS Name tag:

```hcl
Name = "cloud-lab-vpc"
```

Changing one does not automatically change the other.

---

## 5. Execution Plan Review

The initial execution plan proposed:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

### Review outcome

- One VPC would be created.
- No existing infrastructure would be modified.
- No infrastructure would be destroyed.
- The plan matched the assignment requirements.

Status: Approved for execution.

---

## 6. Infrastructure Provisioning

The VPC was successfully provisioned.

### Provisioning evidence

- Terraform state contained the managed VPC.
- AWS CLI returned the provisioned VPC.
- The VPC was available.
- The configured CIDR and tags matched the assignment requirements.

The original apply transcript was not retained.

### AWS-created associated resources

AWS automatically created associated networking resources, including:

- Default security group.
- Default network ACL.
- Default route table.

These resources were not separately declared as Terraform-managed resources.

Terraform recorded their identifiers as attributes of the VPC.

---

## 7. Terraform State Inspection

### Objective

Inspect Terraform state to understand resource identity and infrastructure tracking.

### Observed state metadata

| Property | Observation |
|---|---|
| State format version | 4 |
| Terraform version | 1.17.3 |
| Initial serial | 1 |
| Lineage | Unique state history identifier |

### Recorded resource addresses

```text
data.aws_caller_identity.current
aws_vpc.cloud_lab_vpc
```

### Simplified resource representation

```json
{
  "mode": "managed",
  "type": "aws_vpc",
  "name": "cloud_lab_vpc",
  "instances": [
    {
      "attributes": {
        "id": "<VPC_ID>",
        "cidr_block": "10.0.0.0/16"
      }
    }
  ]
}
```

This is a simplified representation rather than the complete state file.

### Resource identity

Terraform resource address:

```text
aws_vpc.cloud_lab_vpc
```

AWS resource identifier:

```text
<VPC_ID>
```

Terraform uses this association to identify the AWS resource during subsequent operations.

### Key observations

- Terraform Core maintains the state representation.
- The AWS provider communicates with AWS APIs.
- The provider returns resource identifiers and attributes.
- Terraform persists the resulting resource association.
- Subsequent operations use the recorded identity to locate the existing resource.
- The state serial represents state snapshot revisions.
- The lineage identifies a particular state history.

The inspected state also contained structured resource identity information. Such information is provider and resource dependent.

---

## 8. Independent AWS Verification

### Objective

Verify that the actual AWS infrastructure matches the Terraform configuration.

### VPC discovery

```bash
aws ec2 describe-vpcs --profile cloud-lab
```

### Targeted VPC inspection

```bash
aws ec2 describe-vpcs \
  --vpc-ids <VPC_ID> \
  --profile cloud-lab
```

### Verified properties

- VPC exists.
- VPC state is available.
- Primary CIDR is 10.0.0.0/16.
- Instance tenancy is default.
- All required tags are present.
- The lab VPC is not the default VPC.

### DNS attribute verification

The describe-vpcs operation did not return the required DNS attributes.

Separate AWS API operations were required.

```bash
aws ec2 describe-vpc-attribute \
  --vpc-id <VPC_ID> \
  --attribute enableDnsSupport \
  --profile cloud-lab
```

```bash
aws ec2 describe-vpc-attribute \
  --vpc-id <VPC_ID> \
  --attribute enableDnsHostnames \
  --profile cloud-lab
```

### Results

| Attribute | Expected | Actual |
|---|---|---|
| DNS support | true | true |
| DNS hostnames | true | true |

Verification result: Passed.

---

## 9. Infrastructure Convergence

A subsequent Terraform plan was executed.

```bash
terraform plan
```

Result:

```text
No changes. Your infrastructure matches the configuration.
```

This confirmed that Terraform did not identify additional infrastructure changes required to achieve the configured desired state.

---

## 10. Practical Assignment 2.1 — Assessment

### Assessment topics

- Resource identity.
- State loss.
- Infrastructure drift.
- Resource renaming.
- Managed versus unmanaged infrastructure.

### Results

| Scenario | Result |
|---|---|
| Lost Terraform state | Passed |
| External tag modification | Passed |
| Terraform resource renaming | Passed after clarification |
| Managed resource destruction | Passed |
| Automatically created AWS resources | Passed |

Final score: 5/5.

### Assignment status

- Implementation: Complete.
- State inspection: Complete.
- Independent AWS verification: Complete.
- Convergence verification: Complete.
- Assessment: Complete.

The VPC was retained for subsequent Terraform exercises.

---

## 11. Lesson 2.3 — Terraform Resource Lifecycle

### Objective

Understand how Terraform creates, updates, replaces, protects and refactors infrastructure resources.

### Concepts covered

#### Resource operations

- Create.
- Read.
- Update.
- Delete.

#### Terraform execution plan symbols

| Symbol | Meaning |
|---|---|
| + | Create |
| ~ | Update in place |
| - | Destroy |
| -/+ | Destroy and then create replacement |
| +/- | Create replacement and then destroy |

An attribute-level tilde indicates a changed attribute. It does not necessarily mean the entire resource will be updated in place.

### In-place updates versus replacements

An in-place update modifies an existing infrastructure resource while retaining its identity.

A replacement creates a new infrastructure resource with a different identity and removes the original resource.

Whether a particular attribute requires replacement depends on provider behavior and underlying platform capabilities.

For an AWS VPC:

- Tag changes support in-place updates.
- Changing the primary IPv4 CIDR requires replacement.

### Lifecycle rules

| Rule | Purpose |
|---|---|
| prevent_destroy | Reject plans that require destruction of a protected resource |
| create_before_destroy | Create a replacement before destroying the original |
| ignore_changes | Exclude selected attributes from subsequent update reconciliation |
| replace_triggered_by | Trigger replacement based on changes to referenced managed resources or attributes |

### Additional concepts

- Immutable infrastructure.
- Mutable infrastructure.
- Resource replacement ordering.
- Application readiness.
- Infrastructure deletion protection.
- Resource naming conflicts.
- Resource quotas.
- Safe resource address migration.
- Chained moved blocks.
- Infrastructure refactoring across multiple environments.

### Important distinctions

Terraform lifecycle protection is not equivalent to AWS API-level deletion protection.

Creating a replacement before destroying the original does not independently guarantee application availability.

A moved block changes Terraform's resource association without necessarily modifying the actual infrastructure.

A moved block does not override provider replacement requirements.

### Initial lifecycle assessment

Result: 4/4.

---

## 12. Practical Assignment 2.2 — Resource Lifecycle Experiments

### Objective

Experimentally verify Terraform lifecycle behavior while preserving the existing AWS VPC.

### Safety constraints

- Do not execute destructive plans.
- Do not create replacement VPCs.
- Review all plans before applying.
- Preserve the original VPC identifier.
- Restore the baseline infrastructure configuration after each experiment.
- Verify the final infrastructure independently.

### Experiment overview

| Experiment | Status |
|---|---|
| Experiment 1 — prevent_destroy | Complete |
| Experiment 2 — ignore_changes | Complete |
| Experiment 3 — create_before_destroy | Complete |
| Experiment 4 — moved blocks | Complete |

---

### Experiment 1 — Resource Destruction Protection

#### Objective

Verify that prevent_destroy rejects a plan requiring resource replacement.

#### Configuration modification

The VPC primary CIDR was temporarily changed to:

```hcl
cidr_block = "192.168.0.0/16"
```

The following lifecycle rule was introduced:

```hcl
lifecycle {
  prevent_destroy = true
}
```

#### Expected behavior

Terraform should identify that the primary CIDR modification requires VPC replacement but reject the destructive operation.

#### Observed execution plan

```text
-/+ destroy and then create replacement

Plan: 1 to add, 0 to change, 1 to destroy.

Error: Instance cannot be destroyed
```

The CIDR attribute was identified as forcing replacement.

#### Result

The lifecycle rule successfully prevented the generation of a valid executable replacement plan.

No apply operation was performed.

#### Conceptual clarification

Terraform does not silently skip the protected resource and proceed with unrelated operations from an invalid plan.

The requested configuration and lifecycle protection create conflicting requirements.

This does not imply that Terraform apply operations are generally atomic.

#### Baseline restoration

The original CIDR was restored:

```hcl
cidr_block = "10.0.0.0/16"
```

The prevent_destroy rule was retained.

Final plan:

```text
No changes. Your infrastructure matches the configuration.
```

#### Experiment outcome

- Destruction protection verified.
- Original VPC preserved.
- No replacement executed.
- Status: Complete.

---

### Experiment 2 — Ignoring Attribute Changes

#### Objective

Understand how ignore_changes affects reconciliation between configuration and actual infrastructure.

#### Part A — Ignore configuration changes

The Environment tag was changed in Terraform configuration from lab to production.

```hcl
tags = {
  Name        = "cloud-lab-vpc"
  Project     = "cloud-lab"
  Environment = "production"
  ManagedBy   = "Terraform"
}

lifecycle {
  prevent_destroy = true
  ignore_changes  = [tags["Environment"]]
}
```

#### Expected behavior

Terraform should ignore the Environment tag difference during update planning.

#### Observed result

```text
No changes. Your infrastructure matches the configuration.
```

Independent AWS verification confirmed that the actual Environment tag remained lab.

#### Conclusion

ignore_changes can suppress reconciliation of differences introduced by configuration changes, not just external modifications.

---

#### Part B — Introduce external infrastructure drift

The Environment tag was modified directly through the AWS CLI.

```bash
aws ec2 create-tags \
  --resources <VPC_ID> \
  --tags Key=Environment,Value=staging \
  --profile cloud-lab
```

The initial proposed command used lab instead of staging. This was corrected before execution.

AWS create-tags can create or update an existing tag.

#### Independent verification

```bash
aws ec2 describe-vpcs \
  --vpc-ids <VPC_ID> \
  --profile cloud-lab \
  --query 'Vpcs[0].Tags' \
  --output table
```

Observed actual value:

```text
Environment = staging
```

Terraform configuration value:

```text
Environment = production
```

#### Execution plan

```text
No changes. Your infrastructure matches the configuration.
```

#### Conclusion

Terraform refreshed the infrastructure information but did not propose reconciling the ignored Environment tag.

The persisted state value immediately before this plan was not independently inspected.

---

#### Part C — Remove ignore_changes

The ignore_changes rule was removed while retaining prevent_destroy.

The configured Environment tag remained production.

#### Expected behavior

Terraform should propose updating the actual Environment tag from staging to production.

#### Observed plan

```text
~ update in-place

Plan: 0 to add, 1 to change, 0 to destroy.
```

Both tags and tags_all reflected the proposed Environment tag change.

#### Key observations

- tags represents resource-level tags.
- tags_all includes resource-level tags and applicable provider default tags.
- No provider default tags were configured.
- prevent_destroy does not prevent in-place updates.

No apply operation was performed during this part.

---

#### Part D — Restore the baseline

The Environment tag in Terraform configuration was restored to lab.

The ignore_changes rule remained removed.

The prevent_destroy rule remained enabled.

#### Execution plan

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

The plan proposed changing the actual Environment tag from staging to lab.

The plan was approved and applied.

#### Apply result

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

Independent AWS verification confirmed that the Environment tag had returned to lab.

#### Final convergence verification

```text
No changes. Your infrastructure matches the configuration.
```

#### Production scenario assessment

An Auto Scaling Group initially has a desired capacity of three instances.

An external scaling mechanism increases its capacity to eight.

Terraform configuration changes the desired capacity to five while ignore_changes remains enabled for desired_capacity.

Terraform does not reconcile the existing desired capacity to five. The external scaling mechanism remains responsible for managing that attribute.

#### Experiment outcome

- Configuration changes successfully ignored.
- External drift successfully ignored.
- Reconciliation resumed after removing ignore_changes.
- Baseline tag restored.
- Original VPC preserved.
- Status: Complete.

---

### Experiment 3 — Create Before Destroy

#### Objective

Understand replacement ordering and the interaction between create_before_destroy and prevent_destroy.

#### Part A — Combine both lifecycle rules

The primary CIDR was temporarily changed to:

```hcl
cidr_block = "192.168.0.0/16"
```

The lifecycle configuration was changed to:

```hcl
lifecycle {
  prevent_destroy       = true
  create_before_destroy = true
}
```

#### Expected behavior

Terraform should identify a create-first replacement strategy but reject the plan because destruction remains prohibited.

#### Observed result

```text
+/- create replacement and then destroy

Plan: 1 to add, 0 to change, 1 to destroy.

Error: Instance cannot be destroyed
```

#### Conclusion

create_before_destroy changes replacement ordering.

It does not override prevent_destroy.

Both lifecycle rules can coexist, but a replacement requiring destruction remains prohibited.

No apply operation was performed.

---

#### Part B — Temporarily remove prevent_destroy

The prevent_destroy rule was temporarily removed.

The create_before_destroy rule remained enabled.

```hcl
lifecycle {
  create_before_destroy = true
}
```

The modified CIDR remained configured.

#### Observed execution plan

```text
+/- create replacement and then destroy

Plan: 1 to add, 0 to change, 1 to destroy.
```

The plan was valid and did not contain the previous destruction protection error.

#### Hypothetical execution sequence

1. The original VPC exists.
2. Terraform creates the replacement VPC.
3. Both VPCs temporarily coexist.
4. Terraform destroys the original VPC.
5. The replacement remains associated with the configured Terraform resource address.

This sequence was examined conceptually and was not executed.

#### Failure scenario

If AWS rejects the creation of the replacement because of a resource quota, the original resource should not be destroyed as part of that failed create-first replacement.

#### Production considerations

- Temporary infrastructure duplication.
- Additional costs.
- Resource quotas.
- Unique resource names.
- Dependency ordering.
- Application readiness.
- Traffic migration.
- Connection draining.

The replacement infrastructure being successfully created does not necessarily mean the application is ready to serve traffic.

---

#### Part C — Restore the baseline

The original CIDR was restored.

The create_before_destroy rule was removed.

The prevent_destroy rule was restored.

```hcl
cidr_block = "10.0.0.0/16"

lifecycle {
  prevent_destroy = true
}
```

#### Implementation issue

The lifecycle argument was initially misspelled as:

```hcl
prevent_destory
```

The spelling was corrected to prevent_destroy before planning.

#### Final plan

```text
No changes. Your infrastructure matches the configuration.
```

No apply operation was necessary because the temporary replacement configurations had never been applied.

#### Experiment outcome

- Replacement ordering verified.
- Lifecycle rule interaction verified.
- Quota failure scenario understood.
- Original VPC preserved.
- No replacement infrastructure created.
- Status: Complete.

---

### Experiment 4 — Safe Resource Renaming Using Moved Blocks

#### Objective

Rename a Terraform resource without destroying or recreating the associated AWS infrastructure.

#### Initial resource address

```text
aws_vpc.cloud_lab_vpc
```

#### Target resource address

```text
aws_vpc.lab
```

#### Requirements

- Preserve the original VPC identifier.
- Preserve all VPC attributes.
- Preserve all AWS tags.
- Retain prevent_destroy.
- Do not manually edit Terraform state.
- Independently verify the migration.

---

#### Part A — Rename without a moved block

The Terraform resource declaration was renamed from:

```hcl
resource "aws_vpc" "cloud_lab_vpc"
```

To:

```hcl
resource "aws_vpc" "lab"
```

All resource attributes and lifecycle settings remained unchanged.

No moved block was initially introduced.

#### Expected behavior

Terraform should interpret the old resource address as removed and the new address as a separate resource requiring creation.

#### Observed execution plan

```text
# aws_vpc.cloud_lab_vpc will be destroyed
# (because aws_vpc.cloud_lab_vpc is not in configuration)

- resource "aws_vpc" "cloud_lab_vpc"

# aws_vpc.lab will be created

+ resource "aws_vpc" "lab"

Plan: 1 to add, 0 to change, 1 to destroy.
```

#### Important observation

Terraform did not report a prevent_destroy error.

Although prevent_destroy remained in the renamed resource declaration, the original resource declaration was no longer present in configuration.

The lifecycle rule associated with the new address did not protect the old resource address.

#### Additional clarification

This plan contained two separate resource operations:

- Destruction of the old resource address.
- Creation of the new resource address.

This differs from a replacement operation at a single resource address.

The separate operations do not inherently guarantee create-first ordering.

#### Safety outcome

No apply operation was performed.

---

#### Part B — Introduce a moved block

The following migration was introduced:

```hcl
moved {
  from = aws_vpc.cloud_lab_vpc
  to   = aws_vpc.lab
}
```

#### Implementation issue

The moved block was initially placed inside the VPC resource declaration.

This was corrected because moved is a module-level block, unlike lifecycle, which belongs inside a resource declaration.

#### Correct structure

```hcl
resource "aws_vpc" "lab" {
  # Existing resource configuration
}

moved {
  from = aws_vpc.cloud_lab_vpc
  to   = aws_vpc.lab
}
```

#### Observed execution plan

```text
aws_vpc.lab: Refreshing state... [id=<VPC_ID>]

# aws_vpc.cloud_lab_vpc has moved to aws_vpc.lab

Plan: 0 to add, 0 to change, 0 to destroy.
```

The original VPC identifier and attributes were preserved.

#### Conceptual observation

Terraform recognized the address migration during planning.

However, a normal plan operation did not persist the address migration to the state file.

An apply operation was required to persist the migration.

---

#### Part C — Apply the state migration

The migration plan was approved on the condition that no infrastructure creation, modification or destruction was proposed.

The following operation was executed:

```bash
terraform apply
```

The generated plan confirmed:

```text
# aws_vpc.cloud_lab_vpc has moved to aws_vpc.lab

Plan: 0 to add, 0 to change, 0 to destroy.
```

The operation was manually approved.

#### Apply result

```text
Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
```

#### Conclusion

The Terraform resource address migration was persisted without modifying the actual AWS VPC.

This demonstrated that an apply operation can update Terraform state even when no infrastructure CRUD operations are required.

---

#### Part D — Verify the migration

##### Task 1: Verify Terraform state

The initial verification attempt used:

```bash
terraform validate
```

The command succeeded but did not verify the persisted resource address migration.

Terraform validate checks configuration validity rather than the recorded resource