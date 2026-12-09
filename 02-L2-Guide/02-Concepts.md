
# Terraform Interview Questions – Advanced Level

## Q12. What are the best practices for writing a good Terraform module?

**Answer:**

A good Terraform module should be simple, reusable, and easy to maintain.

### Best practices:

1. **One responsibility:** Each module should perform one specific task, such as creating a VPC or an Application Load Balancer (ALB).
2. **Avoid complex modules:** Do not create one large module that handles everything. Also, avoid too many nested modules.
3. **Follow standard file structure:** Keep files like `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, and `README.md`.
4. **Use examples:** Maintain an `examples/` folder to show how to use the module.
5. **Use input validation:** Define required inputs, sensible defaults, descriptions, and validation rules.
6. **Provide useful outputs:** Return important values such as resource IDs and ARNs.
7. **Avoid provider blocks in child modules:** Configure providers in the root module and pass them to child modules.
8. **Follow security best practices:** Include common tags, naming conventions, encryption, and secure defaults in the module.

We can also use `terraform-docs` to automatically generate module documentation.

---

## Q13. How do you version and publish Terraform modules?

**Answer:**

We can store Terraform modules in separate Git repositories or maintain them in folders inside a monorepo.

We use **Semantic Versioning** to manage module versions.

The version format is:

```text
MAJOR.MINOR.PATCH
```

For example: `v1.2.3`

- **Major:** Used for breaking changes.
- **Minor:** Used when adding new features without breaking existing functionality.
- **Patch:** Used for bug fixes.

Consumers should specify or pin the module version so that unexpected changes do not affect their infrastructure.

### Ways to publish Terraform modules:

1. **Public Terraform Registry:** Publish modules so that anyone can use them.
2. **Private Registry:** Use HCP Terraform Private Registry for internal modules.
3. **Git Repository:** Use a Git repository as the module source.

### Example 1: Using a Git repository

```hcl
module "vpc" {
  source = "git::https://github.com/acme/terraform-aws-vpc.git?ref=v1.4.0"
}
```

### Example 2: Using Terraform Registry

```hcl
module "vpc2" {
  source  = "acme/vpc/aws"
  version = "~> 1.4"
}
```

For publishing a public module, the GitHub repository should follow the naming convention:

```text
terraform-<PROVIDER>-<NAME>
```

Example:

```text
terraform-aws-vpc
```

---

## Q14. How do providers work with modules? What is `configuration_aliases`?

**Answer:**

By default, a child module inherits the default provider configuration from its parent module.

If we want to pass a specific provider configuration to a child module, we can use the `providers` argument.

When a child module needs multiple provider configurations, such as deploying resources in two AWS regions, we use `configuration_aliases`.

### Example:

**Inside the child module – versions.tf**

```hcl
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"

      configuration_aliases = [aws.replica]
    }
  }
}
```

**Inside the root module:**

```hcl
module "db" {
  source = "./modules/db"

  providers = {
    aws         = aws
    aws.replica = aws.mumbai
  }
}
```

Here, the child module receives two AWS provider configurations.

### Why should we avoid provider blocks inside child modules?

If a child module contains its own provider configuration, it cannot be used with module-level `count`, `for_each`, or `depends_on`.

It can also create problems when removing resources because Terraform needs the provider configuration to destroy resources properly.

**Best practice:** Configure providers in the root module and pass them to child modules.

---

## Q15. Can you use `count`, `for_each`, and `depends_on` with modules?

**Answer:**

Yes. Terraform supports `count`, `for_each`, and `depends_on` with modules since Terraform 0.13.

### 1. Using count

We can use `count` to create multiple instances of the same module.

### 2. Using for_each

We can use `for_each` to create module instances based on a map or set.

When using `for_each`, we can access module outputs using the key.

Example:

```hcl
module.app["dev"].url
```

This is useful when we want to deploy the same infrastructure for multiple environments or teams.

### 3. Using depends_on

We can use `depends_on` to make one module wait for another module or resource.

However, module-level `depends_on` can make all resources inside the module wait. It may also create additional `known after apply` values and larger plans.

**Best practice:** Use module-level `depends_on` only when it is really required.

---

## Q16. How do you design complex input variables using objects, maps, and optional attributes?

**Answer:**

Terraform supports complex variable types like objects, maps, and lists.

We can use these types to pass multiple related values into a module.

Using typed objects helps Terraform identify incorrect input values early.

We can also use `optional()` to define optional attributes with default values. This feature is available from Terraform 1.3.

### Example:

```hcl
variable "services" {
  type = map(object({
    port      = number
    public    = optional(bool, false)
    instances = optional(number, 2)
  }))

  validation {
    condition = alltrue([
      for s in var.services : s.port > 1024
    ])

    error_message = "Ports must be above 1024."
  }
}
```

### Example input:

```hcl
services = {
  api = {
    port = 8080
  }

  web = {
    port   = 8000
    public = true
  }
}
```

Here:

- `port` is a required attribute.
- `public` is optional and defaults to `false`.
- `instances` is optional and defaults to `2`.
- The validation block ensures that all ports are above 1024.

---

## Q17. Which advanced Terraform expressions and functions should you know?

**Answer:**

Terraform provides many built-in expressions and functions to simplify complex configurations.

Some important ones are:

### 1. For Expressions

Used to create lists or maps by iterating over existing values.

Example:

```hcl
[for s in var.list : upper(s) if s != "x"]
```

This converts list values to uppercase and skips the value `"x"`.

We can also create a map:

```hcl
{for k, v in var.m : k => v.name}
```

### 2. Splat Expression

Used to get the same attribute from multiple resources.

Example:

```hcl
aws_instance.web[*].id
```

It returns the IDs of all matching instances.

### 3. Important Functions

| Function | Purpose |
|---|---|
| `flatten()` | Converts nested lists into a single list. |
| `setproduct()` | Creates all possible combinations of values from sets or lists. |
| `merge()` | Combines multiple maps. |
| `lookup()` | Gets a value from a map using a key and a default value. |
| `zipmap()` | Creates a map using two lists. |
| `try()` | Returns the first expression that does not produce an error. |
| `can()` | Checks whether an expression can be evaluated successfully. |
| `coalesce()` | Returns the first non-null, non-empty string value. |
| `one()` | Returns the single element from a list containing zero or one element, or null if empty. |

### 4. Encoding and Decoding Functions

- `jsonencode()` – Converts Terraform values into JSON.
- `yamlencode()` – Converts Terraform values into YAML.
- `jsondecode()` – Converts JSON into Terraform values.
- `yamldecode()` – Converts YAML into Terraform values.

### 5. Other Useful Functions

- `templatefile()` – Reads a template file and replaces variables.
- `fileset()` – Returns a set of file names matching a pattern.
- `cidrsubnet()` – Calculates subnet CIDR ranges.
- `regex()` – Matches a regular expression.
- `formatdate()` – Formats a timestamp as a date.

**Important:** `timestamp()` returns the current time. Using it directly in resource arguments can cause continuous changes in Terraform plans.

**Best practice:** Practice these functions using:

```bash
terraform console
```

### Example: Using flatten with for_each

We can use `flatten()` to convert nested configuration into a structure that works with `for_each`.

```hcl
locals {
  rules = flatten([
    for sg, ports in var.sg_ports : [
      for p in ports : {
        key  = "${sg}-${p}"
        sg   = sg
        port = p
      }
    ]
  ])
}

resource "aws_vpc_security_group_ingress_rule" "r" {
  for_each = {
    for r in local.rules : r.key => r
  }

  security_group_id = aws_security_group.s[each.value.sg].id
  from_port         = each.value.port
  to_port           = each.value.port
  ip_protocol       = "tcp"
  cidr_ipv4         = "10.0.0.0/16"
}
```

---

## Q18. How do you create a resource conditionally? How do you reference it safely?

**Answer:**

We can create resources conditionally using `count` or `for_each`.

### Method 1: Using count

```hcl
resource "aws_instance" "app" {
  count = var.enabled ? 1 : 0
}
```

If `var.enabled` is true, Terraform creates one instance.

If it is false, Terraform creates zero instances.

### Method 2: Using for_each

```hcl
resource "aws_instance" "app" {
  for_each = var.enabled ? { main = true } : {}
}
```

If enabled, Terraform creates one instance with the key `main`. Otherwise, it creates no instances.

### How do we reference a conditional resource safely?

When using `count`, the resource is treated as a list. If the resource is disabled, the list is empty.

So, directly accessing `[0]` can cause an error.

We can use:

```hcl
one(aws_instance.app[*].id)
```

Or:

```hcl
try(aws_instance.app[0].id, null)
```

These approaches safely handle cases where the resource does not exist.

---

## Q19. What is the difference between preconditions, postconditions, variable validation, and check blocks?

**Answer:**

Terraform provides different validation mechanisms to check inputs, resource assumptions, and infrastructure health.

### 1. Variable Validation

It checks input values before Terraform performs infrastructure operations.

For example, checking whether a port number is within the allowed range.

### 2. Preconditions

A precondition checks whether certain conditions are satisfied before Terraform creates or uses a resource, data source, or output.

For example, checking whether the selected AMI architecture is `x86_64`.

### 3. Postconditions

A postcondition checks the result after a resource or data source operation.

For example, checking whether an EC2 instance has a private DNS name.

### 4. Check Blocks

Check blocks were introduced in Terraform 1.5.

They perform additional health checks. If a check fails, Terraform generates a warning but does not block the apply operation.

For example, checking whether a website returns HTTP 200.

### Example: Preconditions

```hcl
resource "aws_instance" "app" {
  ami           = data.aws_ami.al2023.id
  instance_type = "t3.micro"

  lifecycle {
    precondition {
      condition     = data.aws_ami.al2023.architecture == "x86_64"
      error_message = "AMI must be x86_64."
    }
  }
}
```

Here, Terraform checks the AMI architecture before creating the EC2 instance.

---

## Q20. How do you apply tags consistently in Terraform using default_tags?

**Answer:**

In AWS Terraform, we can use `default_tags` inside the AWS provider block.

These tags are automatically applied to supported AWS resources.

If we define additional tags at the resource level, Terraform combines them with the default tags.

### Example:

```hcl
provider "aws" {
  region = "ap-south-1"

  default_tags {
    tags = {
      Owner = "platform"
      Env   = var.env
    }
  }
}
```

Here, all supported AWS resources automatically receive the `Owner` and `Env` tags.

### What is ignore_tags?

We can use `ignore_tags` in the AWS provider configuration when another system manages certain tags.

It helps Terraform ignore those tags and avoid unnecessary differences in the plan.

**Best practice:** Combine default tags with policy checks to ensure that resources follow the organization's tagging standards.

---

## Q21. Explain Terraform lifecycle in detail.

**Answer:**

The `lifecycle` block controls how Terraform creates, updates, replaces, and deletes resources.

It provides several important arguments.

### 1. create_before_destroy

Terraform creates the replacement resource before destroying the existing resource.

It is useful when we want to reduce downtime.

This behavior can also affect dependencies. If resource A uses `create_before_destroy`, the behavior can spread to resources that A depends on.

We should ensure resource names do not conflict. Using `name_prefix` can help.

### 2. prevent_destroy

It prevents Terraform from destroying a resource while the resource block containing this setting exists in the configuration.

However, if someone removes the entire resource block, this protection is also removed.

For important resources, we should also enable cloud-level protection, such as RDS `deletion_protection`, and use proper review policies.

### 3. ignore_changes

It tells Terraform to ignore changes to selected resource attributes.

It is useful when another system manages certain values, such as:

- Auto Scaling desired count.
- Tags managed by another tool.
- EKS node count.

We can also use:

```hcl
lifecycle {
  ignore_changes = all
}
```

### 4. replace_triggered_by

It forces Terraform to replace a resource when another resource or one of its attributes changes.

### 5. precondition and postcondition

These are used inside the lifecycle block to validate assumptions before an operation and verify results after an operation.

---

## Q22. What is terraform_data? How does it replace null_resource?

**Answer:**

`terraform_data` is a built-in Terraform resource. It does not require an additional provider.

It can store values and work with provisioners.

It also supports the `triggers_replace` argument, which causes the resource to be replaced when a specified value changes.

We can use `terraform_data` with `replace_triggered_by` to trigger the replacement of another resource.

### Example:

```hcl
resource "terraform_data" "cfg" {
  input = filemd5("app.conf")
}

resource "aws_instance" "app" {
  # Other resource configuration

  lifecycle {
    replace_triggered_by = [terraform_data.cfg]
  }
}
```

Here:

1. Terraform calculates the hash of `app.conf`.
2. If the file content changes, the hash changes.
3. The `terraform_data` resource is replaced.
4. The EC2 instance is also replaced because of `replace_triggered_by`.

**Use case:** It is useful when we want to trigger a script or resource replacement whenever a configuration file changes.

---

## Q23. How should you configure servers using user_data, provisioners, Packer, or Ansible?

**Answer:**

Terraform provides different ways to configure servers, but each approach has a different purpose.

### 1. user_data

`user_data` is commonly used with cloud-init to execute scripts when an EC2 instance starts for the first time.

It is useful for basic server setup and bootstrapping.

By default, changing user data does not automatically replace the instance. We can enable:

```hcl
user_data_replace_on_change = true
```

### 2. Packer / Custom AMI

Packer is used to create custom machine images with the required software and configurations already installed.

Terraform can then launch EC2 instances using these prepared AMIs.

This approach is faster and more repeatable. It also supports immutable infrastructure.

### 3. Ansible

Ansible is used for configuration management.

It helps install software, configure services, manage files, and maintain long-running servers.

### 4. Provisioners

Terraform provisioners can execute scripts or commands on local or remote machines.

However, they are generally considered a last option because:

- Terraform does not track their internal actions in state.
- They can be difficult to retry.
- Remote provisioners require connectivity, usually through SSH.

**Best practice:** Use Terraform for infrastructure provisioning, Packer for building images, and Ansible for server configuration. Use provisioners only when other options are not suitable.

---

## Q24. How do you handle API rate limits, slow resources, and timeouts in Terraform?

**Answer:**

Sometimes Terraform operations become slow or fail because cloud providers have API rate limits or because certain resources take a long time to create.

We can handle these situations in different ways.

### 1. Reduce Parallelism

If we receive errors like `Rate exceeded` or throttling, we can reduce the number of parallel operations.

Example:

```bash
terraform apply -parallelism=5
```

### 2. Configure Provider Retries

We can configure provider retry settings, such as `max_retries`, where supported.

### 3. Configure Timeouts

Some AWS resources, such as RDS, CloudFront, and EKS, can take a long time to create, update, or delete.

We can use a `timeouts` block to allow more time.

### Example:

```hcl
resource "aws_db_instance" "db" {
  # Other resource configuration

  timeouts {
    create = "60m"
    delete = "60m"
  }
}
```

### 4. Split Large Terraform Stacks

Instead of managing everything in one large state file, we can divide infrastructure into smaller stacks.

This reduces the number of operations in each run.

---

## Q25. What are some common gotchas in AWS Terraform code?

**Answer:**

There are some common issues in AWS Terraform configurations that can cause unexpected changes or errors.

### 1. Inline vs Separate Security Group Rules

We should avoid managing the same security group rules using both inline ingress/egress blocks and separate rule resources.

They can conflict with each other and cause continuous changes.

Choose one approach and use it consistently.

### 2. Perpetual Differences

Sometimes Terraform shows changes in every plan even when we have not intentionally changed the configuration.

Common reasons include:

- API responses that change formatting.
- JSON policy ordering differences.
- Use of `timestamp()`.
- Tags modified by external tools.

We can use `jsonencode()` for consistent JSON generation and configure tag handling properly.

### 3. Resource Replacement

Some AWS resource attributes can force Terraform to replace the entire resource instead of updating it.

Examples include certain changes to:

- Resource names.
- AMIs.
- Subnets.
- Availability Zones.
- Database engines.

Always check the plan carefully for messages indicating that a resource must be replaced.

### 4. List Ordering with count

When we use `count` with a list, changing the list order can affect resource indexes and cause unexpected changes.

Using `for_each` with stable keys is generally a better approach.

### 5. S3 Bucket Deletion

Terraform cannot normally delete a non-empty S3 bucket.

For non-production environments, we can use:

```hcl
force_destroy = true
```

This allows Terraform to delete the bucket along with its objects.

**Important:** Use `force_destroy = true` carefully because it can permanently delete bucket contents.
