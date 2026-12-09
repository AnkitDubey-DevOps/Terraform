
# Terraform Interview Questions – Advanced Level

## Q1. What happens internally when you run `terraform plan` and `terraform apply`?

**Answer:**

In simple words, Terraform reads our configuration, checks the current infrastructure, and identifies the difference between what we want and what already exists.

### Steps performed during `terraform plan`:

1. Terraform loads all `.tf` files and variables.
2. It reads the state file to understand what resources it manages.
3. It refreshes the state by checking the actual resources in the cloud through API calls. We can skip this using `-refresh=false`.
4. It builds a dependency graph to understand which resources depend on others.
5. It compares the desired configuration with the current infrastructure.
6. Finally, it creates an execution plan showing which resources need to be created, updated, replaced, or deleted.

### What happens during `terraform apply`?

- Terraform follows the dependency graph and executes the planned changes.
- Independent resources can be created in parallel.
- By default, Terraform runs up to 10 operations in parallel. We can change this using `-parallelism=N`.
- Dependent resources wait until their required resources are ready.
- Terraform updates the state as operations complete.

**Cross-question: Why can a large Terraform plan take more time?**

**Answer:** Terraform refreshes resources by making API calls to the cloud provider. If there are many resources, these API calls can take time. Splitting a large infrastructure into smaller state files or stacks can help.

---

## Q2. What is inside the Terraform state file? What are serial and lineage?

**Answer:**

The Terraform state file is a JSON file that stores information about the infrastructure managed by Terraform.

It mainly contains:

- `version` – State file format version.
- `terraform_version` – Terraform version used.
- `serial` – A counter that increases whenever the state changes.
- `lineage` – A unique ID created when the state is first initialized.
- `outputs` – Output values defined in Terraform.
- `resources` – Resource details, IDs, attributes, and dependencies.

### What is Serial?

Serial is a counter that increases whenever Terraform updates the state.

It prevents an older state file from overwriting a newer state file.

### What is Lineage?

Lineage is a unique ID assigned when a state file is created.

It helps Terraform identify whether two state files belong to the same infrastructure or different infrastructures.

If the lineage is different, Terraform treats them as separate states.

**Cross-question: Can we edit the state file manually?**

**Answer:** It is not recommended because manual changes can damage the state. We should use Terraform state commands or code-based blocks like `moved`, `import`, and `removed`. If manual editing is absolutely necessary, take a backup first.

---

## Q3. How do you migrate Terraform state from local to remote backend or from one backend to another?

**Answer:**

We can migrate Terraform state by updating the backend configuration and running:

```bash
terraform init -migrate-state
```

Terraform asks for confirmation and copies the existing state to the new backend.

### Difference between `-migrate-state` and `-reconfigure`

- `-migrate-state` – Copies the existing state to the newly configured backend.
- `-reconfigure` – Ignores the previous backend configuration and initializes Terraform with the new backend settings without migrating the old state.

### Safe migration steps:

1. Take a backup of the existing state.

```bash
terraform state pull > backup.tfstate
```

2. Make sure nobody else is running Terraform operations.
3. Update the backend configuration.
4. Run:

```bash
terraform init -migrate-state
```

5. Verify the migration by running:

```bash
terraform plan
```

6. Confirm that Terraform shows `No changes`.

---

## Q4. Backend blocks cannot use variables. How do you handle multiple environments?

**Answer:**

Terraform backend blocks do not support variables.

To manage multiple environments like Dev, QA, and Production, we can use **partial backend configuration**.

We define the backend in the Terraform code and pass environment-specific configuration during initialization.

This allows us to use the same Terraform code for multiple environments without duplicating the configuration.

### Example:

**backend.tf**

```hcl
terraform {
  backend "s3" {}
}
```

**env/dev.backend.hcl**

```hcl
bucket = "acme-tf-state-dev"
key    = "app/terraform.tfstate"
region = "ap-south-1"
```

Initialize Terraform using:

```bash
terraform init -backend-config=env/dev.backend.hcl
```

For other environments, we can pass their respective backend configuration files.

---

## Q5. How do you secure Terraform remote state?

**Answer:**

Terraform state can contain sensitive information like resource IDs, IP addresses, and passwords. So, we must protect it like a secret.

### Ways to secure remote state:

1. **Enable encryption:** Use server-side encryption such as SSE-KMS for S3.
2. **Enable versioning:** It helps recover previous state versions if the current state gets corrupted.
3. **Block public access:** Never allow public access to the state bucket.
4. **Use IAM permissions:** Allow only authorized users and CI/CD roles to access the state.
5. **Enable locking:** Prevent multiple users from modifying the state at the same time.
6. **Enable access logging:** Track access to the state bucket.
7. **Never commit state files to Git:** Add state files to `.gitignore`.
8. **Protect secrets:** Use ephemeral values and write-only arguments where supported, or fetch secrets at runtime.

**Cross-question: Is `sensitive = true` enough to protect secrets?**

**Answer:** No. It only hides sensitive values from normal Terraform CLI output. The values can still be stored in the state file and saved plan files.

---

## Q6. How does Terraform state locking work? What are `-lock-timeout` and `force-unlock`?

**Answer:**

State locking prevents multiple users or processes from modifying the same Terraform state at the same time.

Before performing an operation that can modify the state, Terraform creates a lock.

For example, with the S3 backend and DynamoDB, Terraform creates a lock entry using a conditional write. If the lock already exists, another operation cannot acquire it.

Newer versions of the S3 backend also support native S3 lock files using:

```hcl
use_lockfile = true
```

The lock contains information about who created it, when it was created, and which operation is running.

### Important commands:

**1. `-lock-timeout=5m`**

Terraform waits up to five minutes to acquire the lock instead of failing immediately.

```bash
terraform apply -lock-timeout=5m
```

**2. `terraform force-unlock ID`**

It manually removes a stale lock.

Use it only after confirming that no Terraform operation is currently running.

**3. `-lock=false`**

It disables state locking.

This is risky because multiple operations can modify the state at the same time. We should avoid using it.

---

## Q7. Explain Terraform state commands: `mv`, `rm`, `replace-provider`, `pull`, and `push`.

**Answer:**

Terraform provides state commands to manage resources directly in the state file.

### 1. `terraform state mv`

It moves or renames a resource address in the state file without destroying the actual resource.

Example:

```bash
terraform state mv aws_instance.old aws_instance.new
```

It is useful when refactoring Terraform code or moving resources between modules.

### 2. `terraform state rm`

It removes a resource from Terraform state, but the actual resource continues running in the cloud.

Example:

```bash
terraform state rm aws_instance.example
```

### 3. `terraform state replace-provider`

It changes the provider source recorded in the state file.

Example:

```bash
terraform state replace-provider old new
```

It is useful when changing a provider namespace or source.

### 4. `terraform state pull`

It downloads and displays the current state file.

```bash
terraform state pull
```

### 5. `terraform state push`

It uploads a local state file to the configured backend.

```bash
terraform state push backup.tfstate
```

This command is risky because it can overwrite remote state. Terraform checks serial and lineage to help prevent unsafe updates.

**Best practice:** Always take a state backup before performing state operations. Prefer code-based blocks like `moved`, `import`, and `removed` because they can be reviewed through pull requests.

---

## Q8. What are `moved`, `import`, and `removed` blocks in Terraform?

**Answer:**

Terraform provides code-based blocks to manage changes in state.

They help us manage state through Terraform configuration instead of manually running state commands.

### 1. Moved Block

The `moved` block tells Terraform that a resource has been renamed or moved to another address.

It helps prevent Terraform from destroying and recreating the resource unnecessarily.

### 2. Import Block

The `import` block helps bring an existing cloud resource under Terraform management.

We can import an existing resource into Terraform state during an apply operation.

Terraform 1.7 introduced support for `for_each` in import blocks and the `-generate-config-out` option to generate resource configuration.

### 3. Removed Block

The `removed` block tells Terraform to stop managing a resource.

If we use `lifecycle { destroy = false }`, Terraform removes the resource from state but keeps the actual resource running.

Without this setting, Terraform destroys the resource.

**Example:**

```hcl
removed {
  from = aws_s3_bucket.old_logs

  lifecycle {
    destroy = false
  }
}
```

---

## Q9. What are unknown values and "known after apply"? Why does `for_each` sometimes fail?

**Answer:**

In Terraform, some values are not available during the planning stage. They are created or known only after the resource is applied.

For example, resource IDs and ARNs may be available only after resource creation.

Terraform needs to know the number of resources and their keys during the planning stage.

If the `for_each` keys depend on values that are known only after apply, Terraform gives an error.

### Example of incorrect usage:

```hcl
for_each = toset(aws_subnet.private[*].id)
```

Here, subnet IDs may not be known during planning.

### Correct approach:

Use input values with keys that are already known during planning.

```hcl
for_each = var.subnet_names
```

The keys are known during planning, while the values can contain information that becomes available later.

### How can we fix this issue?

1. Use known input values, such as names or maps, as `for_each` keys.
2. Split the infrastructure into separate Terraform stacks or applies.
3. As a last option, use `terraform apply -target` to create the required resources first. This should not be part of regular Terraform workflows.

---

## Q10. What is the Terraform dependency graph? What does "Error: Cycle" mean?

**Answer:**

Terraform creates a dependency graph to understand the relationship between different resources.

The graph contains resources, variables, outputs, and providers. Arrows represent dependencies between them.

Terraform uses this graph to decide the correct order for creating, updating, and deleting resources.

### What is a Cycle Error?

A cycle error happens when two or more resources depend on each other.

For example:

- Resource A depends on Resource B.
- Resource B also depends on Resource A.

Terraform cannot decide which resource should be created first.

### How can we fix it?

We need to break the circular dependency.

For example, when two security groups reference each other through inline rules, we can create the security groups first and define their rules separately using resources like:

- `aws_security_group_rule`
- `aws_vpc_security_group_ingress_rule`

### How can we visualize the dependency graph?

Run:

```bash
terraform graph | dot -Tpng > g.png
```

This generates a PNG image of the Terraform dependency graph.

---

## Q11. What are ephemeral values and write-only arguments in Terraform?

**Answer:**

Earlier, sensitive information such as passwords could be stored in the Terraform state file.

Terraform introduced ephemeral values and write-only arguments to help prevent certain sensitive values from being stored in state or saved plan files.

### 1. Ephemeral Values

Ephemeral values are temporary values that exist only during a Terraform operation.

They are not saved in the state file or plan file.

Terraform 1.10 introduced support for ephemeral variables, outputs, and resources.

For example, we can read a password from a secrets manager and use it during an operation without storing it in Terraform state.

### 2. Write-only Arguments

Terraform 1.11 introduced write-only arguments.

Terraform sends the value to the provider, but does not store that argument's value in the state file.

For example, a database password can be passed to a resource using a supported write-only argument.

**Important:** The provider must support ephemeral values and write-only arguments for us to use these features.
