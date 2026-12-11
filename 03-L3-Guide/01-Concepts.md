
# Terraform Interview Questions – L3

## Q1. Explain how Terraform Core and Providers communicate with each other. What is the responsibility of each?

**Answer:**

Terraform has two main components: **Terraform Core** and **Providers**.

### 1. Terraform Core

Terraform Core is the main Terraform binary. It is responsible for:

- Reading and parsing Terraform configuration files.
- Evaluating expressions and variables.
- Building the dependency graph.
- Managing the state file.
- Deciding the execution order of resources.

### 2. Providers

Providers are separate programs, usually written in Go, that communicate with Terraform Core using gRPC.

Providers are responsible for interacting with external platforms like AWS, Azure, and GCP.

Terraform Core does not directly communicate with AWS APIs. Instead, it sends requests to the AWS provider, and the provider communicates with AWS.

### Important provider operations:

| Operation | Purpose |
|---|---|
| `GetProviderSchema` | Gets information about available resources, arguments, and attributes. |
| `ValidateResourceConfig` | Validates resource configuration. |
| `ReadResource` | Reads the current resource details from the cloud during refresh. |
| `PlanResourceChange` | Determines the expected resource changes and whether replacement is required. |
| `ApplyResourceChange` | Creates, updates, or deletes resources. |
| `ImportResourceState` | Imports existing resources into Terraform state. |
| `UpgradeResourceState` | Upgrades older state formats to newer formats. |

### How are providers installed?

Terraform downloads providers from a registry using their source address.

Example:

```hcl
source = "hashicorp/aws"
```

Terraform also uses the dependency lock file (`.terraform.lock.hcl`) to verify provider selections and checksums.

**Cross-question: What does "Provider produced inconsistent result after apply" mean?**

**Answer:**

It usually indicates a provider bug.

The provider returns one expected value during the planning stage but returns a different value after applying the changes.

It is generally not caused by incorrect Terraform configuration.

We should check the provider version, try a suitable upgrade or pin a known working version, and report the issue to the provider maintainers.

---

## Q2. How does Terraform decide whether to update a resource in place or replace it?

**Answer:**

Terraform decides whether a resource needs an update or replacement based on the provider's resource schema.

Some resource attributes require the resource to be recreated when their values change.

These attributes are marked as `ForceNew` in older provider SDK terminology. In the Terraform Plugin Framework, providers can use the `RequiresReplace` plan modifier.

### 1. Update in Place

If an attribute supports updating, Terraform calls the provider to update the existing resource without destroying it.

### 2. Resource Replacement

If an attribute requires replacement, Terraform destroys the existing resource and creates a new one.

In the Terraform plan, replacement is commonly shown using:

```text
-/+ 
```

It means the existing resource will be destroyed and a new one will be created.

### Important resource attribute types:

| Attribute Type | Meaning |
|---|---|
| Required | Must be provided by the user. |
| Optional | Can be provided or omitted. |
| Computed | Its value is calculated or returned by the provider. |
| Optional + Computed | The user can provide a value, or the provider can calculate it if omitted. |

### Example:

Changing certain attributes like an AMI, subnet, Availability Zone, or database name may require resource replacement, depending on the resource schema.

**Best practice:** Always review the complete Terraform plan, especially changes marked as `forces replacement`, instead of checking only the summary.

---

## Q3. What are unknown values, null, and sensitive marks in Terraform?

**Answer:**

Terraform uses unknown values, null values, and sensitive marks to handle different types of data.

### 1. Unknown Values

An unknown value means Terraform does not know the actual value during the planning stage.

It is usually displayed as:

```text
(known after apply)
```

For example, an EC2 instance ID is not available until the instance is created.

Terraform tracks unknown values through expressions.

However, unknown values cannot be used where Terraform needs to know the value during planning, such as:

- `count`
- `for_each` keys
- Provider configuration
- Certain dependency decisions

### 2. Null

`null` means that a value is not set.

Assigning `null` to an argument is generally treated the same as omitting that argument.

It is useful when we want to conditionally provide values.

Example:

```hcl
instance_type = var.use_large_instance ? "t3.large" : null
```

### 3. Sensitive

The `sensitive` mark tells Terraform to hide sensitive values in normal CLI output.

It also follows the value through expressions. So, outputs built from sensitive values are also treated as sensitive.

Example:

```hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```

We can use `nonsensitive()` to remove the sensitive mark when we are sure it is safe.

**Important:** `sensitive = true` only hides values from display. It does not remove them from the state file.

---

## Q4. When does a data source get read: during plan or apply? Why does it matter?

**Answer:**

Terraform can read a data source during either the planning or applying stage.

### 1. Read During Plan

If all the arguments required by the data source are already known, Terraform reads it during the planning stage.

This is useful because we can see the actual data source values early in the plan.

### 2. Read During Apply

If an argument is unknown during planning, Terraform delays reading the data source until the apply stage.

This can happen when:

- The data source depends on a resource that has not been created yet.
- The data block has a `depends_on` relationship with a resource that has pending changes.

In this case, values returned by the data source become `known after apply`.

### Why does it matter?

Resources that depend on these unknown values may also show additional changes in the plan, including possible resource replacement.

Sometimes, this can cause confusing or repeated plan differences.

**Best practice:**

- Avoid unnecessary `depends_on` on data sources.
- Pass resource references directly wherever possible.
- Allow Terraform to identify natural dependencies automatically.

---

## Q5. How does Terraform destroy ordering work? What are destroy-time provisioners and plan-destroy?

**Answer:**

Terraform destroys resources in the reverse order of their dependencies.

For example:

If Resource B depends on Resource A, Terraform destroys Resource B first and then Resource A.

This ensures that dependent resources are removed before the resources they depend on.

### Important commands:

**1. Preview resource destruction**

```bash
terraform plan -destroy
```

This shows which resources Terraform will destroy without actually deleting them.

**2. Destroy infrastructure**

```bash
terraform destroy
```

This executes the destruction of managed resources.

### What are destroy-time provisioners?

Destroy-time provisioners are provisioners that execute commands before Terraform deletes a resource.

Example:

```hcl
provisioner "local-exec" {
  when    = destroy
  command = "echo Resource is being destroyed"
}
```

However, they are fragile because:

- They depend on the resource configuration being available.
- They may fail if the required configuration is no longer valid.
- They do not run if the resource block is removed from the configuration before destruction.

**Best practice:** Prefer cloud-native cleanup mechanisms, such as lifecycle hooks and `force_destroy`, instead of relying on destroy-time provisioners.

---

## Q6. How are Terraform resource instances addressed, and why does it matter during refactoring?

**Answer:**

Terraform identifies every managed resource using a unique resource address.

The address tells Terraform where the resource exists in the configuration and state.

### Example:

```text
module.net.aws_subnet.private["a"]
```

This address identifies a subnet named `private["a"]` inside the `net` module.

### Why are resource addresses important?

If we change a resource address by:

- Renaming a resource.
- Moving a resource into a module.
- Changing from `count` to `for_each`.

Terraform may consider the old resource removed and the new resource as a completely different resource.

This can result in unnecessary destruction and recreation.

### How can we prevent this?

We can use a `moved` block or the `terraform state mv` command to tell Terraform that the resource has only changed its address.

**Important difference:**

- **Resource address:** Terraform's name for the resource.
- **Resource ID:** The actual identifier assigned by the cloud provider.

We should preserve resource identity during refactoring to avoid unnecessary replacements.

---

## Q7. What are provider-defined functions, and why must provider configurations be available early?

**Answer:**

Terraform supports provider-defined functions that allow providers to expose their own functions.

This feature was introduced in Terraform 1.8.

We can call these functions using the following format:

```hcl
provider::NAME::function(...)
```

For example, a provider may expose a function to parse an ARN.

### Why must provider configurations be available early?

Terraform needs provider configuration during the planning stage.

Therefore, provider configuration arguments must be known at plan time.

If provider configuration depends on a resource that Terraform has not created yet, it can create a dependency problem.

### Example:

Consider an EKS cluster and the Kubernetes provider.

If the Kubernetes provider needs connection details from an EKS cluster that has not been created yet, Terraform may face a chicken-and-egg problem.

The provider needs the cluster details, but the cluster does not exist yet.

**Best practice:** Keep provider configurations independent of resources that need to be created in the same operation whenever possible.

---

## Q8. Why are sets and nested blocks a common source of noisy Terraform diffs?

**Answer:**

In Terraform, a set is an unordered collection of unique values.

Unlike lists, sets do not maintain element order or indexes.

Because of this, when one element changes, Terraform may show it as removing one element and adding another.

### Why do nested blocks cause noisy diffs?

Nested blocks that use set behavior can create confusing plan differences.

For example, inline security group rules can sometimes show unnecessary changes when one rule is modified.

### How can we avoid this?

Instead of managing multiple rules inside one resource, we can use separate resources for each rule.

For example:

```hcl
resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.web.id
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
  cidr_ipv4         = "10.0.0.0/16"
}
```

Each rule has its own resource address and can be managed independently.

**Best practice:** Prefer separate, individually addressable resources when stable identity and clearer Terraform plans are important.

---

## Q9. How does Terraform handle count and for_each keys internally? What rules should we follow?

**Answer:**

Terraform uses resource instance keys to identify individual instances created with `count` or `for_each`.

These keys become part of the resource address in the state file.

### Rules for count and for_each:

1. Keys must be known during the planning stage.
2. `for_each` keys must be strings when using a map. When using a set, its elements must be strings.
3. Keys should be stable and should not change frequently.
4. Avoid using generated resource IDs as `for_each` keys because they may not be available during planning.
5. Changing a key changes the resource address and may cause Terraform to consider it a different resource.

### Example:

```hcl
resource "aws_instance" "app" {
  for_each = {
    dev  = "t3.micro"
    prod = "t3.large"
  }

  instance_type = each.value
}
```

Here, `dev` and `prod` are stable keys used to identify the instances.

### Why should we use stable keys?

If we change a key, Terraform may plan to destroy the old instance and create a new one.

If the key change is only due to refactoring, we can use a `moved` block to preserve the existing resource.

**Best practice:** Use meaningful and stable keys, such as environment names or business names, instead of array positions or generated IDs.
