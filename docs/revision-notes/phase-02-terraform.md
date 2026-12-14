# Phase 2 — Terraform and Infrastructure as Code

## Consolidated Revision Notes

**Coverage:** Lessons 2.1–2.3

---

# Lesson 2.1 — Declarative vs. Imperative Infrastructure Management

## 1. Imperative Infrastructure Management

Imperative infrastructure management involves explicitly defining the steps required to achieve a particular infrastructure outcome.

The operator determines:

- Which operations must be performed.
- The order in which they must occur.
- How existing infrastructure should be handled.
- How failures should be managed.

### Example

To provision an EC2 instance:

1. Create a VPC.
2. Create a subnet.
3. Create a security group.
4. Launch an EC2 instance.

The operator explicitly specifies the operations.

### Mental model

Imperative infrastructure management answers:

**How do I achieve the desired outcome?**

---

## 2. Declarative Infrastructure Management

Declarative infrastructure management involves defining the desired infrastructure configuration rather than explicitly specifying every operation required to achieve it.

Terraform determines the operations necessary to achieve that configuration.

### Example

```hcl
resource "aws_vpc" "example" {
  cidr_block = "10.0.0.0/16"
}
```

The configuration declares that a VPC with the specified CIDR should exist.

Terraform determines whether it needs to create, update or replace a resource.

### Mental model

Declarative infrastructure management answers:

**What should the infrastructure look like?**

---

## 3. Imperative vs. Declarative

| Characteristic | Imperative | Declarative |
|---|---|---|
| Primary focus | Operations | Desired state |
| Operation selection | Operator | Infrastructure management tool |
| Execution ordering | Explicitly controlled | Often dependency-driven |
| Repeated execution | Depends on implementation | Generally converges toward desired state |
| Example | AWS CLI scripts | Terraform |

Imperative scripts can also be designed to be idempotent. Idempotency is not exclusive to declarative tools.

---

## 4. Idempotency

Idempotency means that repeatedly performing an operation produces the same intended outcome without introducing unnecessary additional changes.

### Example

A Terraform configuration declares one VPC.

The first successful apply creates the VPC.

Subsequent applies should not create additional VPCs when the configuration, state and actual infrastructure remain consistent.

### Mental model

**Running the same operation repeatedly should not keep changing an already-correct outcome.**

---

## 5. Infrastructure Convergence

Convergence is the process of bringing actual infrastructure into alignment with its desired configuration.

Terraform identifies differences and determines the operations required to resolve them.

A converged infrastructure may produce the following plan result:

```text
No changes. Your infrastructure matches the configuration.
```

This does not necessarily mean that every aspect of the infrastructure is identical to the configuration.

Some attributes may be:

- Intentionally ignored.
- Managed externally.
- Outside Terraform's management scope.

---

## 6. Terraform vs. Kubernetes Reconciliation

Terraform and Kubernetes both support declarative management.

However, their reconciliation models differ.

| Terraform | Kubernetes |
|---|---|
| Reconciles infrastructure during operations | Controllers continuously reconcile workloads |
| Typically requires an explicit execution trigger | Controllers run continuously |
| Generates an execution plan | Controllers determine corrective actions |
| Does not independently monitor infrastructure continuously | Continuously observes relevant cluster resources |

### Example

If someone manually deletes a Terraform-managed EC2 instance, Terraform does not immediately recreate it.

A subsequent Terraform operation can detect the missing instance and propose recreating it.

If a pod managed by a Kubernetes Deployment is deleted, Kubernetes controllers work to restore the desired replica count automatically.

External automation can schedule Terraform executions, but continuous reconciliation is not Terraform's default behavior.

---

# Lesson 2.2 — Terraform State

## 7. The Three-Part Terraform Mental Model

Terraform infrastructure management involves three important representations.

### Configuration

Describes the desired infrastructure.

### State

Records infrastructure resource associations and previously observed resource attributes.

### Actual infrastructure

Represents the resources that currently exist in the infrastructure provider.

### Mental model

```text
Configuration = What should exist

State = What Terraform has recorded

Actual infrastructure = What really exists
```

Terraform uses these representations to determine the necessary infrastructure operations.

---

## 8. Why Terraform Needs State

Terraform state serves several purposes:

- Associates resource addresses with real infrastructure resources.
- Records resource attributes.
- Stores output values.
- Records dependency-related metadata.
- Supports infrastructure planning.
- Tracks resource identity across operations.

Without state, Terraform generally cannot automatically determine which existing infrastructure resources belong to a particular configuration.

### Analogy

Think of Terraform state as an inventory register.

The configuration describes the items you want.

The register records which specific items you own.

The actual infrastructure represents the physical items themselves.

---

## 9. Terraform Resource Addresses

Consider:

```hcl
resource "aws_vpc" "lab" {
  cidr_block = "10.0.0.0/16"
}
```

The resource address is:

```text
aws_vpc.lab
```

It consists of:

| Component | Value |
|---|---|
| Resource type | aws_vpc |
| Local resource name | lab |

More complex addresses can also contain module paths and resource instance indexes or keys.

The Terraform resource address is not the AWS resource identifier.

---

## 10. Terraform Address vs. Provider Identifier

| Terraform address | AWS identifier |
|---|---|
| aws_vpc.lab | vpc-xxxxxxxx |
| Defined through Terraform configuration | Assigned by AWS |
| Identifies a Terraform resource instance | Identifies an actual AWS resource |

Terraform state maintains the association between these identities.

Changing an AWS Name tag does not change the Terraform resource address.

Changing the Terraform resource address does not automatically change the AWS Name tag.

---

## 11. How Terraform Establishes Resource Identity

During initial provisioning:

1. Terraform determines that a resource must be created.
2. Terraform invokes the relevant provider.
3. The provider communicates with the infrastructure platform.
4. The platform creates the resource.
5. The provider returns resource identity and attribute information.
6. Terraform records the resource association in state.

During subsequent operations, the recorded identity helps the provider locate the existing infrastructure resource.

### Mental model

```text
Terraform resource address
          ↓
Recorded resource identity
          ↓
Actual infrastructure resource
```

---

## 12. Terraform Core vs. Terraform Providers

### Terraform Core

Responsible for:

- Reading configuration.
- Evaluating expressions.
- Building dependency graphs.
- Coordinating planning and execution.
- Managing state.

### Terraform providers

Responsible for:

- Communicating with infrastructure APIs.
- Defining supported resource types.
- Reading infrastructure attributes.
- Implementing resource operations.
- Providing resource-specific planning behavior.

### Example

Terraform Core determines that an AWS VPC needs to be created.

The AWS provider performs the relevant AWS API operations.

---

## 13. Terraform State Metadata

Terraform state contains metadata that helps identify and manage state snapshots.

| Field | Purpose |
|---|---|
| version | State file format version |
| terraform_version | Terraform version associated with the snapshot |
| serial | State snapshot revision number |
| lineage | Identifier for a particular state history |
| resources | Recorded resources and attributes |
| outputs | Recorded output values |

### Serial

The serial helps distinguish successive state snapshots.

### Lineage

The lineage identifies a particular state history.

Two independently created state files generally have different lineages.

### Mental model

Lineage identifies the history.

Serial identifies a revision within that history.

---

## 14. State Refresh

Terraform state may become outdated because infrastructure can be modified outside Terraform.

During normal planning, Terraform refreshes its understanding of managed infrastructure through provider operations.

### Example

Previously recorded Environment tag:

```text
lab
```

Actual AWS Environment tag:

```text
production
```

Configured Environment tag:

```text
lab
```

Terraform can detect the difference and propose restoring the configured value.

A normal plan can refresh Terraform's working representation of infrastructure without persisting those refreshed values to the state file.

An appropriate apply operation persists the resulting state.

---

## 15. Infrastructure Drift

Infrastructure drift occurs when actual infrastructure diverges from its expected configuration.

### Common causes

- Manual console changes.
- AWS CLI operations.
- External automation.
- Scaling mechanisms.
- Resource deletion.
- Changes performed by other infrastructure management tools.

### Example

Terraform configures an EC2 instance with a particular security group.

An administrator manually changes the security group.

Terraform may detect the difference during a subsequent plan.

### Important distinction

Drift is not always undesirable.

Some infrastructure attributes are intentionally managed by external systems.

---

## 16. What Happens When Terraform State Is Lost?

Suppose an AWS VPC exists, but the Terraform state recording its identity is deleted.

The configuration still declares the VPC.

Terraform may propose creating a new VPC because it no longer has the association with the original resource.

Terraform does not generally search AWS for resources with matching tags and automatically adopt them.

### Recovery options

- Restore a valid state backup.
- Import the existing resource.
- Reconstruct the required resource associations carefully.

### Mental model

**Losing state does not delete infrastructure. It causes Terraform to lose its recorded knowledge of infrastructure.**

---

## 17. Terraform Import

Import establishes an association between an existing infrastructure resource and a Terraform resource address.

It allows Terraform to begin managing infrastructure that already exists.

### Important considerations

- Import does not normally recreate the infrastructure.
- The resource configuration must ultimately describe the intended infrastructure.
- Import alone does not guarantee that configuration matches actual infrastructure.
- A subsequent plan may propose changes.

### Mental model

Import is infrastructure adoption, not infrastructure creation.

---

## 18. Removing Resources from State

Removing a resource association from Terraform state does not automatically destroy the actual infrastructure.

However, if its resource declaration remains in configuration, Terraform may subsequently propose creating another resource.

### Comparison

| Operation | Effect |
|---|---|
| Destroy resource | Removes actual infrastructure |
| Remove resource from state | Removes Terraform's recorded association |
| Import resource | Establishes a recorded association |
| Move resource address | Changes an existing recorded association |

State management operations must be performed carefully.

---

## 19. Local vs. Remote State

### Local state

State is stored locally, typically in a Terraform state file.

Advantages:

- Simple setup.
- Suitable for initial learning.
- No additional backend infrastructure required.

Disadvantages:

- Difficult collaboration.
- Risk of local file loss.
- Limited centralized access management.
- Manual sharing introduces security and consistency risks.

### Remote state

State is stored using a remote backend.

Advantages may include:

- Centralized state storage.
- Shared infrastructure management.
- Access controls.
- State versioning.
- State locking.

These capabilities depend on the selected backend and its configuration.

Remote storage alone does not guarantee that all security and locking features are enabled.

---

## 20. State Locking

State locking prevents conflicting Terraform operations from modifying the same state concurrently when supported by the backend.

### Scenario

Two engineers attempt to apply infrastructure changes simultaneously.

Without effective locking:

- Both may work from outdated infrastructure information.
- Conflicting operations may occur.
- Resource associations may be overwritten.
- Infrastructure and state may become inconsistent.

### Mental model

State locking is similar to a concurrency control mechanism that protects shared state.

It does not prevent administrators or external systems from modifying infrastructure directly.

---

## 21. Abandoned State Locks

A Terraform process may terminate unexpectedly while holding a state lock.

Before removing a lock, verify that no active operation still owns it.

Removing a valid lock can allow concurrent operations and cause state consistency problems.

### Recovery considerations

- Identify the lock owner.
- Confirm the original operation has stopped.
- Inspect infrastructure and state.
- Recover state if necessary.
- Release an abandoned lock only when safe.

---

## 22. Terraform Apply Is Not Atomic

Terraform apply operations are not equivalent to database transactions.

### Scenario

Terraform attempts to create three resources.

The first two succeed.

The third fails.

The first two resources may remain provisioned.

Terraform normally records successfully completed operations in state, although failures involving state persistence can require additional recovery.

Terraform does not automatically roll back every successful infrastructure operation.

### Mental model

Terraform apply is a coordinated series of infrastructure operations, not an all-or-nothing transaction.

---

## 23. State Recovery Is Not Infrastructure Rollback

Restoring an older Terraform state snapshot restores Terraform's recorded information.

It does not automatically reverse infrastructure changes.

### Example

An EC2 instance was replaced.

Restoring a state snapshot containing the original instance identifier does not recreate the original instance.

The restored state may now refer to infrastructure that no longer exists.

### Mental model

**Restoring the inventory register does not restore the physical inventory.**

---

## 24. Terraform State Security

Terraform state may contain sensitive information, including:

- Infrastructure identifiers.
- Resource attributes.
- Database credentials.
- Access tokens.
- Secret values.
- Network configuration.

Marking a value as sensitive can hide it from certain Terraform displays, but does not necessarily prevent it from being stored in state.

### Security practices

- Restrict state access.
- Encrypt remote state where supported.
- Avoid committing state to Git.
- Protect state backups.
- Protect saved execution plans.
- Use secure authentication mechanisms.
- Redact sensitive information from shared documentation.

---

# Lesson 2.3 — Terraform Resource Lifecycle

## 25. Infrastructure Resource Operations

Terraform manages infrastructure through four fundamental operations.

| Operation | Purpose |
|---|---|
| Create | Provision infrastructure |
| Read | Retrieve infrastructure information |
| Update | Modify existing infrastructure |
| Delete | Remove infrastructure |

These are commonly referred to as CRUD operations.

The provider implements resource-specific behavior.

---

## 26. Terraform Execution Plan Symbols

| Symbol | Meaning |
|---|---|
| + | Create |
| ~ | Update in place |
| - | Destroy |
| -/+ | Destroy and then create replacement |
| +/- | Create replacement and then destroy |

### Important distinction

A tilde beside an individual attribute indicates that its value is changing.

It does not necessarily mean that the resource itself will be updated in place.

A resource marked for replacement can also contain attributes marked with a tilde.

Always inspect the resource-level operation.

---

## 27. In-Place Updates

An in-place update modifies an existing infrastructure resource while preserving its identity.

### Example

Changing an AWS VPC tag from lab to production.

The VPC identifier remains unchanged.

### Mental model

Renovating an existing building without demolishing it.

---

## 28. Resource Replacement

A replacement occurs when Terraform must create a new infrastructure resource instead of modifying the existing resource in place.

### Example

Changing the primary IPv4 CIDR of an AWS VPC.

AWS does not support changing that primary CIDR in place.

Terraform therefore proposes replacing the VPC.

### Consequences

- A new infrastructure resource identifier.
- Possible downtime.
- Potential data loss.
- Dependency changes.
- Additional temporary costs.

### Mental model

Demolishing an existing building and constructing another, or constructing the replacement before demolishing the original.

---

## 29. Who Determines Whether Replacement Is Required?

Replacement behavior depends on:

- Provider resource implementation.
- Provider planning behavior.
- Infrastructure API capabilities.
- Terraform lifecycle configuration.
- Explicit replacement requests.

Terraform Core coordinates the execution plan using this information.

Not every infrastructure attribute supports in-place modification.

---

## 30. Terraform Lifecycle Rules

Lifecycle rules allow infrastructure engineers to influence how Terraform manages resources.

The four rules covered in this lesson are:

| Rule | Main purpose |
|---|---|
| prevent_destroy | Destruction protection |
| create_before_destroy | Replacement ordering |
| ignore_changes | Attribute reconciliation control |
| replace_triggered_by | Replacement triggers |

### Mental model

```text
prevent_destroy       → Can Terraform destroy it?

create_before_destroy → In what order is it replaced?

ignore_changes        → Which differences should be ignored?

replace_triggered_by  → What additional changes trigger replacement?
```

---

## 31. prevent_destroy

The prevent_destroy rule instructs Terraform to reject plans that require destroying the protected resource.

### Example

```hcl
resource "aws_vpc" "lab" {
  cidr_block = "10.0.0.0/16"

  lifecycle {
    prevent_destroy = true
  }
}
```

### Behavior

| Operation | Allowed? |
|---|---|
| Initial creation | Yes |
| Read operation | Yes |
| In-place update | Yes |
| Replacement requiring destruction | No |
| Destruction while protection remains configured | No |

### Production use cases

- Databases.
- Critical storage resources.
- Production networking infrastructure.
- Infrastructure containing important persistent data.

---

## 32. Limitations of prevent_destroy

prevent_destroy is a Terraform configuration-level safeguard.

It is not an AWS API-level deletion protection mechanism.

It does not prevent:

- Manual deletion through the AWS console.
- Deletion through AWS CLI operations.
- Deletion by other authorized infrastructure tools.
- Terraform destruction after the protected resource declaration is removed.

### Critical scenario

A production RDS resource has prevent_destroy enabled.

An engineer removes its entire resource declaration.

Terraform can propose destroying the database because the lifecycle rule is no longer present.

### Production recommendation

Use multiple protection layers:

- Terraform prevent_destroy.
- Cloud-native deletion protection.
- IAM restrictions.
- Infrastructure plan reviews.
- Backups and recovery procedures.

This approach is called defense in depth.

---

## 33. Invalid Plans vs. Non-Atomic Applies

Suppose Terraform detects that a protected VPC requires replacement.

The plan is rejected because prevent_destroy prohibits the required destruction.

Terraform does not silently ignore the protected resource and proceed with unrelated operations from that invalid plan.

However, this does not mean Terraform apply operations are atomic.

### Distinction

An invalid plan prevents execution of that plan.

A valid plan can still experience partial failures during execution.

---

## 34. create_before_destroy

By default, Terraform generally destroys an existing resource before creating its replacement.

The create_before_destroy rule reverses this ordering.

```hcl
lifecycle {
  create_before_destroy = true
}
```

### Default replacement

```text
Original resource
       ↓
Destroy original
       ↓
Create replacement
```

### Create-first replacement

```text
Original resource
       ↓
Create replacement
       ↓
Original and replacement coexist
       ↓
Destroy original
```

### Primary benefit

Reduces the infrastructure availability gap associated with destroy-first replacement.

---

## 35. create_before_destroy Does Not Guarantee Zero Downtime

Consider an EC2 instance running a Spring Boot application behind an Application Load Balancer.

Creating a replacement EC2 instance does not necessarily mean:

- Java is installed.
- The application is deployed.
- Application configuration is available.
- Database connectivity works.
- The instance is registered with the load balancer.
- Application health checks have passed.

### Desired production replacement sequence

1. Provision replacement infrastructure.
2. Install or initialize the application.
3. Retrieve required configuration.
4. Register the replacement with the load balancer.
5. Confirm application readiness.
6. Shift traffic to the replacement.
7. Drain connections from the original.
8. Terminate the original.

Additional deployment and readiness mechanisms are required to ensure this sequence is respected.

### Mental model

**Infrastructure readiness is not the same as application readiness.**

---

## 36. create_before_destroy Limitations

### Resource quotas

Creating a replacement may exceed infrastructure service quotas.

### Naming conflicts

Some infrastructure resources require unique names.

The original and replacement cannot coexist if they require the same unique name.

Possible solutions include stable unique naming strategies or service-specific deployment mechanisms.

### Additional costs

Both resources may temporarily exist and incur charges.

### Dependencies

Dependent infrastructure may require coordinated changes.

Terraform can propagate create-before-destroy behavior to dependencies where required by its dependency graph.

### Failure behavior

If replacement creation fails, the original resource should not be destroyed as part of that failed create-first replacement.

However, other operations in the overall apply may already have succeeded.

---

## 37. Combining prevent_destroy and create_before_destroy

```hcl
lifecycle {
  prevent_destroy       = true
  create_before_destroy = true
}
```

These rules can coexist.

However, create_before_destroy does not override prevent_destroy.

| Scenario | Outcome |
|---|---|
| Initial creation | Allowed |
| In-place update | Allowed |
| No changes required | Allowed |
| Replacement requiring destruction | Rejected |

### Mental model

create_before_destroy controls the order of replacement.

prevent_destroy determines whether the required destruction is permitted.

---

## 38. ignore_changes

The ignore_changes rule tells Terraform to exclude selected resource attributes from subsequent update reconciliation.

### Example

```hcl
lifecycle {
  ignore_changes = [tags["Environment"]]
}
```

Terraform does not attempt to reconcile differences in the selected tag during normal update planning.

Other non-ignored attributes remain subject to normal reconciliation.

---

## 39. ignore_changes and Configuration Changes

A common misconception is that ignore_changes only ignores changes made outside Terraform.

It can also suppress reconciliation of changes made to the Terraform configuration itself.

### Example

| Representation | Environment tag |
|---|---|
| Original configuration | lab |
| Actual infrastructure | staging |
| Updated configuration | production |

If the Environment tag is ignored, Terraform does not normally update staging to production.

The actual tag can remain staging.

---

## 40. ignore_changes During Initial Creation

Ignored attributes are still considered when creating a new resource.

### Example

```hcl
resource "aws_autoscaling_group" "example" {
  desired_capacity = 3

  lifecycle {
    ignore_changes = [desired_capacity]
  }

  # Other required configuration omitted.
}
```

During initial creation, Terraform uses the configured desired capacity of three.

Subsequent changes to the existing desired capacity are ignored during update planning.

A newly created replacement also uses the applicable configured creation values.

### Mental model

ignore_changes does not mean Terraform never uses the attribute.

It means Terraform does not normally reconcile that attribute during updates.

---

## 41. Production Scenario: Auto Scaling Groups

Suppose Terraform initially creates an Auto Scaling Group with three instances.

A scaling policy increases its desired capacity to ten.

An engineer changes the Terraform configuration to five.

The lifecycle rule remains:

```hcl
ignore_changes = [desired_capacity]
```

### Expected behavior

Terraform does not reconcile the existing desired capacity from ten to five.

The external scaling mechanism remains responsible for managing capacity.

### If ignore_changes is removed

Terraform can propose updating the desired capacity from ten to five.

### If a new Auto Scaling Group is created

Terraform uses the configured initial desired capacity of five.

### Mental model

ignore_changes allows controlled sharing of management responsibility between Terraform and external systems.

---

## 42. Risks of ignore_changes

Overusing ignore_changes can hide important infrastructure differences.

Potential risks include:

- Undetected configuration inconsistencies.
- Security-related drift.
- Unclear infrastructure ownership.
- Unexpected differences between environments.

Use ignore_changes only when there is a deliberate reason for another system to manage the attribute.

---

## 43. replace_triggered_by

The replace_triggered_by rule allows Terraform to replace a resource when a referenced managed resource or attribute has a qualifying planned change.

### Example

```hcl
resource "aws_instance" "app" {
  # Instance configuration omitted.

  lifecycle {
    replace_triggered_by = [
      aws_ssm_parameter.app_config
    ]
  }
}
```

If Terraform plans an update or replacement of the referenced SSM parameter, Terraform can replace the EC2 instance even when the instance's own configured attributes remain unchanged.

### Important limitation

replace_triggered_by references managed resources or their attributes.

Plain input variables and local values do not have their own resource lifecycle.

A terraform_data resource can be used when a plain value needs to participate in replacement-triggering behavior.

---

## 44. Production Scenario: Application Configuration

Consider a Spring Boot application that retrieves configuration from AWS Systems Manager Parameter Store during startup.

The application cannot dynamically reload its configuration.

An SSM parameter changes.

The EC2 instance itself has no configuration changes.

Without an appropriate replacement trigger, Terraform may update the parameter without replacing the EC2 instance.

With replace_triggered_by, the parameter change can trigger instance replacement.

### Alternative approaches

Instance replacement is not always the best solution.

Other options include:

- Restarting the application.
- Dynamically refreshing application configuration.
- Performing a rolling deployment.
- Using an Auto Scaling Group instance refresh.

The appropriate approach depends on application architecture and availability requirements.

---

## 45. replace_triggered_by vs. depends_on

These mechanisms solve different problems.

| Mechanism | Purpose |
|---|---|
| depends_on | Establish dependency ordering |
| replace_triggered_by | Trigger resource replacement |

### depends_on example

```hcl
depends_on = [
  aws_ssm_parameter.app_config
]
```

This establishes an explicit dependency on the SSM parameter.

It does not independently instruct Terraform to replace the EC2 instance whenever the parameter changes.

Dependency ordering can affect creation, reading, updating and destruction operations as appropriate.

### Mental model

depends_on answers:

**What must be handled before this resource?**

replace_triggered_by answers:

**What additional change should cause this resource to be replaced?**

---

## 46. Combining Replacement Triggers and Ordering

```hcl
lifecycle {
  replace_triggered_by = [
    aws_ssm_parameter.app_config
  ]

  create_before_destroy = true
}
```

When Terraform plans a qualifying SSM parameter change:

- replace_triggered_by causes the EC2 instance to require replacement.
- create_before_destroy causes the replacement to be created before the original instance is destroyed.

Appropriate dependencies must ensure the required configuration is available when the replacement initializes.

Application readiness must still be managed separately.

### Mental model

One rule determines when replacement happens.

The other determines the order of replacement.

---

## 47. Mutable vs. Immutable Infrastructure

### Mutable infrastructure

Existing infrastructure is modified after provisioning.

Examples:

- Installing software on an existing EC2 instance.
- Updating application configuration.
- Applying operating system patches.

### Immutable infrastructure

Infrastructure is replaced rather than modified when significant changes are required.

Examples:

- Building a new AMI.
- Creating replacement EC2 instances.
- Migrating traffic to the replacements.
- Removing the original instances.

### Comparison

| Mutable | Immutable |
|---|---|
| Modifies existing infrastructure | Replaces infrastructure |
| May be faster for small changes | Often improves deployment consistency |
| Can accumulate configuration drift | Can reduce configuration drift |
| Retains resource identity | Usually introduces new resource identities |

Immutable infrastructure still requires appropriate deployment, monitoring and availability mechanisms.

---

# Safe Infrastructure Refactoring

## 48. Renaming Terraform Resources

Suppose Terraform manages:

```hcl
resource "aws_vpc" "network" {
  cidr_block = "10.0.0.0/16"
}
```

The resource is renamed to:

```hcl
resource "aws_vpc" "core" {
  cidr_block = "10.0.0.0/16"
}
```

Without a migration declaration, Terraform sees:

- An old resource address that no longer exists in configuration.
- A new resource address that does not exist in state.

The expected plan is:

```text
Plan: 1 to add, 0 to change, 1 to destroy.
```

Terraform does not automatically infer that the two declarations represent the same intended infrastructure resource.

---

## 49. The moved Block

A moved block declares that an existing Terraform resource address has changed.

```hcl
moved {
  from = aws_vpc.network
  to   = aws_vpc.core
}
```

Terraform can preserve the association with the original AWS VPC.

If no other infrastructure changes are required, the plan can report:

```text
Plan: 0 to add, 0 to change, 0 to destroy.
```

### Mental model

A moved block changes the label in Terraform's inventory register without replacing the physical item.

---

## 50. Placement of moved Blocks

A moved block is declared at module level.

It is not placed inside a resource's lifecycle block or resource declaration.

### Correct structure

```hcl
resource "aws_vpc" "core" {
  cidr_block = "10.0.0.0/16"

  lifecycle {
    prevent_destroy = true
  }
}

moved {
  from = aws_vpc.network
  to   = aws_vpc.core
}
```

### Distinction

lifecycle controls resource management behavior.

moved declares a resource address migration.

---

## 51. Planning vs. Applying a Resource Move

During planning, Terraform recognizes the resource address migration.

The migration is incorporated into Terraform's working representation of state.

During apply, Terraform persists the resulting resource address association.

### Important observation

An apply can report:

```text
Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
```

Despite zero infrastructure CRUD operations, Terraform state may have changed.

### Mental model

**A state change is not necessarily an infrastructure change.**

---

## 52. moved Blocks vs. prevent_destroy

Consider a VPC with prevent_destroy enabled.

The resource is renamed without a moved block.

Terraform may propose destroying the original resource because its original declaration is absent.

The prevent_destroy rule in the newly named resource declaration does not protect the old resource address.

A moved block establishes the association between the old and new addresses.

This prevents unnecessary destruction caused solely by the rename.

---

## 53. Chained Resource Address Migrations

Suppose a resource is renamed multiple times.

```text
Version 1: aws_vpc.network

Version 2: aws_vpc.main

Version 3: aws_vpc.core
```

Version 3 can retain the migration history:

```hcl
moved {
  from = aws_vpc.network
  to   = aws_vpc.main
}

moved {
  from = aws_vpc.main
  to   = aws_vpc.core
}
```

Terraform can follow the complete migration chain.

An environment running version 1 can upgrade directly to version 3 without first applying version 2.

---

## 54. Why Historical moved Blocks Matter

Consider three environments.

| Environment | Current address |
|---|---|
| Development | aws_vpc.core |
| Staging | aws_vpc.main |
| Production | aws_vpc.network |

With both moved blocks:

- Development requires no migration.
- Staging migrates from main to core.
- Production migrates from network through main to core.

If the first moved block is removed, production loses its migration path.

Terraform may propose destroying the original VPC and creating a new one.

### Mental model

Moved blocks are similar to database schema migration history.

Different environments may be running different versions and require historical migrations to upgrade safely.

---

## 55. Are moved Blocks Repeatedly Applied?

Once the resource address migration is persisted, the old resource address no longer exists in that state.

Retaining the moved block does not cause Terraform to repeatedly migrate the same resource.

The block remains useful for other environments that have not yet migrated.

Removing historical moved blocks should be considered a potentially breaking change for consumers using older configurations.

---

## 56. moved Blocks Do Not Prevent All Replacements

Consider:

```hcl
moved {
  from = aws_vpc.network
  to   = aws_vpc.core
}
```

At the same time, the primary VPC CIDR changes from:

```text
10.0.0.0/16
```

To:

```text
192.168.0.0/16
```

Terraform recognizes the original resource through the moved block.

However, the AWS provider still identifies that the primary CIDR modification requires replacement.

Terraform therefore proposes replacing the VPC unless another constraint, such as prevent_destroy, rejects the plan.

### Mental model

A moved block preserves resource identity during address refactoring.

It does not override infrastructure platform limitations.

---

## 57. Separate Create and Destroy vs. Resource Replacement

### Separate operations

An unsafe resource rename may produce:

```text
- aws_vpc.network
+ aws_vpc.core
```

Terraform treats these as different resource addresses.

The operations do not inherently guarantee create-first ordering.

### Replacement

A replacement at one resource address may produce:

```text
-/+ aws_vpc.core
```

Or:

```text
+/- aws_vpc.core
```

Terraform recognizes that an existing managed resource requires replacement.

### Key distinction

Identical operation counts do not necessarily imply identical execution semantics.

Both scenarios may report:

```text
Plan: 1 to add, 0 to change, 1 to destroy.
```

Always inspect the individual resource actions.

---

# Verification and Operational Safety

## 58. Terraform Validation vs. State Inspection

| Operation | Purpose |
|---|---|
| terraform validate | Checks configuration validity |
| terraform plan | Determines proposed infrastructure changes |
| terraform apply | Executes planned operations and persists resulting state |
| terraform state list | Lists recorded resource addresses |
| terraform state show | Displays recorded resource attributes |

Successful configuration validation does not prove that infrastructure exists or that a resource migration has been persisted.

---

## 59. Why Independent Infrastructure Verification Matters

Terraform state inspection displays recorded infrastructure information.

That information may be outdated.

Independent AWS verification queries the actual infrastructure platform.

### Recommended verification layers

1. Validate the configuration.
2. Review the execution plan.
3. Inspect recorded state.
4. Query the actual infrastructure.
5. Verify infrastructure convergence.

For application deployments, also verify application health and functionality.

### Mental model

Configuration tells you what you want.

State tells you what Terraform has recorded.

AWS tells you what actually exists.

Application health checks tell you whether the infrastructure is serving its intended purpose.

---

## 60. Terraform Production Safety Principles

- Review every infrastructure plan.
- Investigate unexpected destruction.
- Preserve historical migration declarations.
- Protect critical infrastructure with multiple safeguards.
- Understand provider replacement requirements.
- Avoid unnecessary manual state modifications.
- Secure state and saved execution plans.
- Understand which system owns each infrastructure attribute.
- Account for replacement costs and quotas.
- Verify application readiness independently.
- Confirm actual infrastructure after important changes.

---

# Technical Interview Preparation

## Question 1

What is the difference between declarative and imperative infrastructure management?

### Model answer

Imperative infrastructure management defines the operations required to achieve an outcome. Declarative infrastructure management defines the desired outcome and allows the management tool to determine the necessary operations.

Terraform follows a declarative approach by evaluating configuration, state and actual infrastructure to determine required changes.

---

## Question 2

Why does Terraform need state?

### Model answer

Terraform state maintains associations between resource addresses and actual infrastructure resources. It also records resource attributes and metadata required for infrastructure management.

Without state, Terraform may lose the association with existing infrastructure and propose creating duplicate resources.

---

## Question 3

What happens if Terraform state is deleted?

### Model answer

The actual infrastructure remains intact, but Terraform loses its recorded resource associations. Subsequent plans may propose creating resources that already exist.

Recovery may involve restoring a valid state backup or importing the existing infrastructure.

---

## Question 4

Is Terraform apply atomic?

### Model answer

No. Terraform performs infrastructure operations that can succeed or fail independently. If an operation fails after other operations have succeeded, the successfully completed infrastructure changes may remain.

Terraform does not automatically roll back the entire apply.

---

## Question 5

What is Terraform state locking?

### Model answer

State locking prevents conflicting Terraform operations from modifying the same state concurrently when supported by the backend.

It helps maintain state consistency but does not prevent infrastructure modifications performed outside Terraform.

---

## Question 6

Does restoring Terraform state roll back infrastructure?

### Model answer

No. Restoring state restores Terraform's recorded infrastructure information. It does not automatically reverse changes to actual infrastructure.

The restored state must be reconciled carefully with actual infrastructure.

---

## Question 7

What is the difference between an in-place update and resource replacement?

### Model answer

An in-place update modifies an existing resource while preserving its infrastructure identity.

A replacement creates a new resource and removes the original, typically resulting in a new infrastructure identifier.

Replacement requirements depend on provider behavior and platform capabilities.

---

## Question 8

Does prevent_destroy guarantee that infrastructure cannot be deleted?

### Model answer

No. prevent_destroy rejects Terraform plans that require destroying a resource while its lifecycle protection remains configured.

It does not prevent external deletion or destruction after the resource declaration is removed.

Production infrastructure should also use cloud-native deletion protection and appropriate IAM controls.

---

## Question 9

Does create_before_destroy guarantee zero downtime?

### Model answer

No. It changes infrastructure replacement ordering by creating the replacement before destroying the original.

Application readiness, health checks, traffic migration and connection draining must still be handled appropriately.

---

## Question 10

Can prevent_destroy and create_before_destroy be combined?

### Model answer

Yes. However, prevent_destroy still rejects replacement plans requiring destruction.

create_before_destroy changes replacement ordering but does not override destruction protection.

---

## Question 11

Does ignore_changes only ignore external modifications?

### Model answer

No. It can also suppress reconciliation of differences introduced through configuration changes.

Ignored attributes are still considered during resource creation but are excluded from normal update reconciliation.

---

## Question 12

Why might you ignore the desired capacity of an Auto Scaling Group?

### Model answer

An external scaling policy may be responsible for adjusting the group's desired capacity dynamically.

Ignoring desired_capacity prevents Terraform from repeatedly resetting the externally managed capacity to a static configured value.

---

## Question 13

What is the difference between depends_on and replace_triggered_by?

### Model answer

depends_on establishes dependency ordering between resources.

replace_triggered_by causes a resource to be replaced when a referenced managed resource or attribute has a qualifying planned change.

Dependency ordering alone does not imply resource replacement.

---

## Question 14

How do you safely rename a Terraform resource?

### Model answer

Use a moved block to declare the migration from the original resource address to the new address.

Terraform can then preserve the existing infrastructure association instead of treating the rename as a separate destruction and creation.

---

## Question 15

Why should historical moved blocks be retained?

### Model answer

Different environments may be running different configuration versions.

Historical moved blocks allow environments to follow the complete resource migration path, including when intermediate configuration versions are skipped.

Removing them prematurely can cause unexpected destruction and creation.

---

## Question 16

Does a moved block prevent resource replacement?

### Model answer

It prevents unnecessary replacement caused solely by a resource address change.

It does not override provider replacement requirements resulting from other configuration changes.

For example, changing the primary IPv4 CIDR of an AWS VPC still requires replacement.

---

## Question 17

Can Terraform apply change state without changing infrastructure?

### Model answer

Yes. A resource address migration can update Terraform state without creating, modifying or destroying actual infrastructure.

The apply result may report zero resources added, changed or destroyed.

---

## Question 18

Why should Terraform-managed infrastructure be independently verified?

### Model answer

Terraform state records infrastructure information but may not always reflect the latest actual infrastructure.

Independent verification through provider APIs helps confirm that the expected infrastructure exists and that important properties remain correct.

---

## Question 19

What is infrastructure drift?

### Model answer

Infrastructure drift occurs when actual infrastructure diverges from its expected configuration.

Terraform can detect many such differences during planning and propose corrective operations.

Some differences may be intentionally managed by external systems and excluded from reconciliation.

---

## Question 20

How would you safely replace an EC2 instance running a production application?

### Model answer

I would use an appropriate create-first or rolling replacement strategy, ensure the replacement instance has the required application and configuration, register it with the load balancer, verify application health, migrate traffic and drain connections before terminating the original instance.

I would also review capacity limits, infrastructure costs, dependencies and recovery procedures.

---

# Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Declarative | Define the desired outcome |
| Imperative | Define the required operations |
| Idempotency | Repeated execution should preserve the intended outcome |
| Convergence | Bring infrastructure toward desired state |
| Configuration | What should exist |
| State | What Terraform has recorded |
| Actual infrastructure | What really exists |
| Resource address | Terraform's resource reference |
| Resource identifier | Provider's resource identity |
| Import | Adopt existing infrastructure |
| State locking | Prevent conflicting state operations |
| Drift | Difference between expected and actual infrastructure |
| In-place update | Preserve resource identity |
| Replacement | Introduce a new resource identity |
| prevent_destroy | Reject required destruction |
| create_before_destroy | Create replacement first |
| ignore_changes | Exclude selected update differences |
| replace_triggered_by | Introduce replacement triggers |
| depends_on | Establish dependency ordering |
| moved | Migrate resource addresses |
| validate | Check configuration validity |
| plan | Preview proposed operations |
| apply | Execute operations and persist resulting state |

---

# Final Mental Models

## Terraform's core responsibility

Terraform translates desired infrastructure configuration into infrastructure operations using recorded state and provider capabilities.

## State

State is an infrastructure inventory and association register, not the infrastructure itself.

## Lifecycle

Lifecycle rules influence Terraform's decisions about resource updates, replacement and destruction.

## Refactoring

Resource address changes must be communicated to Terraform when existing infrastructure identity needs to be preserved.

## Availability

Infrastructure creation does not guarantee application readiness.

## Safety

A successful plan is not a guarantee of a successful apply.

A successful apply is not a guarantee of a healthy application.

A converged configuration is not a guarantee that every infrastructure attribute is managed or verified.

Production infrastructure engineering requires configuration management, operational verification, security, reliability and cost awareness.

---

# Learning Progress

| Lesson | Assessment |
|---|---|
| 2.1 — Declarative infrastructure | 3/3 |
| 2.2 — Terraform state | Passed |
| 2.3 — Initial lifecycle assessment | 4/4 |
| 2.3 — Practical lifecycle experiments | 4/4 completed |
| 2.3 — Final lifecycle assessment | 5/5 after clarifications |

## Next lesson

Lesson 2.4 — Variables, Locals and Outputs.