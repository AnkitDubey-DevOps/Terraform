
# Terraform Interview Questions and Answers – L1 (Part 2)

## Q14. What are Input Variables? Which types exist?

**Answer:**

Input variables are used to make Terraform code reusable. Instead of hardcoding values in our configuration files, we define variables and pass values whenever required.

Terraform supports the following variable types:

**Basic Types:**
- `string`
- `number`
- `bool`

**Complex Types:**
- `list`
- `set`
- `map`
- `object`
- `tuple`

A variable can also have a default value, description, validation, and sensitive settings.

**Example:**

```hcl
variable "instance_type" {
  type        = string
  default     = "t3.micro"
  description = "EC2 size"

  validation {
    condition     = contains(["t3.micro", "t3.small"], var.instance_type)
    error_message = "Use t3.micro or t3.small."
  }
}
```

**Usage:**

```hcl
instance_type = var.instance_type
```

---

## Q15. How can you pass variable values, and what is the precedence?

**Answer:**

In Terraform, we can pass variable values in different ways:

1. Default value inside the variable block.
2. Environment variables using `TF_VAR_variable_name`.
3. `terraform.tfvars` file.
4. `*.auto.tfvars` files.
5. Using `-var-file` command-line option.
6. Using `-var` command-line option.
7. Terraform prompts us for a value if no value is provided.

**Variable Precedence (Lowest to Highest):**

```text
Default Value
     ↓
Environment Variable (TF_VAR_)
     ↓
terraform.tfvars
     ↓
*.auto.tfvars
     ↓
-var / -var-file
```

If multiple values are provided, Terraform uses the value with higher precedence. For multiple command-line assignments, the later value takes priority.

**Easy Way to Remember:**

The closer the value is to the command line, the higher its priority.

---

## Q16. What are Outputs in Terraform?

**Answer:**

Outputs are used to display useful information after Terraform creates infrastructure.

For example, after creating an EC2 instance, we can use outputs to display its public IP address or load balancer DNS.

Outputs are also used to share information from a child module with its parent module or with another configuration through remote state.

We can use `sensitive = true` to hide output values in normal CLI output.

**Example:**

```hcl
output "public_ip" {
  value = aws_instance.web.public_ip
}
```

---

## Q17. What is the difference between Variables and Locals?

**Answer:**

Variables and locals are both used to store values in Terraform, but they have different purposes.

- **Variables:** These are input values provided from outside the module. Their values can be changed by the person using the module.
- **Locals:** These are named expressions used inside the module to avoid repeating the same values or expressions. They cannot be directly overridden by the caller.

**Example:**

```hcl
locals {
  common_tags = {
    Project = "shop"
    Env     = var.env
  }
}
```

**Usage:**

```hcl
tags = local.common_tags
```

**In simple words:** Variables receive values from outside, while locals help us reuse values inside Terraform code.

---

## Q18. What is a Data Source in Terraform?

**Answer:**

A data source is used to read information about existing infrastructure without creating or managing that infrastructure.

For example, we can use a data source to get information about an existing VPC or fetch the latest Amazon Linux AMI.

We define a data source using the `data` block.

**Example:**

```hcl
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }
}
```

We can access its information using:

```hcl
data.aws_ami.al2023.id
```

**Cross Question: What is the difference between Resource and Data Source?**

**Answer:**

- **Resource:** Used to create and manage infrastructure.
- **Data Source:** Used only to read information about existing infrastructure.

---

## Q19. What is the Terraform State File? Why is it important?

**Answer:**

The Terraform state file (`terraform.tfstate`) is a JSON file that keeps information about the infrastructure managed by Terraform.

It stores resource IDs, attributes, and other details.

Terraform uses the state file to:

- Track existing infrastructure.
- Compare the actual infrastructure with the configuration.
- Identify what changes are required.
- Understand resource dependencies.
- Make Terraform plans faster.

**Important Points:**

- The state file can contain sensitive information like database passwords.
- Never commit the state file to Git.
- Never edit the state file manually.
- If we lose the state file, Terraform may lose track of the infrastructure it manages.

---

## Q20. What is a Remote Backend? Why do we use it? What is State Locking?

**Answer:**

A backend defines where Terraform stores its state file and how Terraform operations are performed.

There are two common types:

1. **Local Backend:** Stores the state file on our local machine.
2. **Remote Backend:** Stores the state file in a remote storage location like AWS S3, Azure Blob Storage, GCS, or HCP Terraform.

**Why do we use Remote Backend?**

- Multiple team members can access shared state.
- State can be stored securely with encryption.
- Versioning helps recover previous state versions.
- State locking prevents multiple users from modifying the state simultaneously.

**What is State Locking?**

State locking prevents two users or processes from running Terraform operations that modify the same state at the same time.

It helps avoid state corruption and conflicts.

**Example: AWS S3 Backend**

```hcl
terraform {
  backend "s3" {
    bucket         = "my-tf-state"
    key            = "prod/network.tfstate"
    region         = "ap-south-1"
    encrypt        = true
    dynamodb_table = "tf-locks"

    # Alternatively, use:
    # use_lockfile = true
  }
}
```

**Note:** Traditionally, AWS S3 backends used DynamoDB for state locking. Newer Terraform versions also support native S3 locking using `use_lockfile = true`. DynamoDB-based locking is deprecated.

**Cross Question: Can we use variables inside a backend block?**

**Answer:**

No, we cannot directly use Terraform variables like `var.x` inside a backend block.

We can use partial backend configuration or pass backend configuration using the `-backend-config` option.

---

## Q21. What are the important Terraform State Commands?

**Answer:**

Terraform provides different state commands to inspect and manage the state file.

| Command | Purpose |
|---|---|
| `terraform state list` | Lists all resources stored in the state file. |
| `terraform state show ADDRESS` | Shows details of a particular resource. |
| `terraform state mv OLD NEW` | Moves or renames a resource address in the state. |
| `terraform state rm ADDRESS` | Removes a resource from state without deleting the actual resource. |
| `terraform state pull` | Downloads the current state file. |
| `terraform state push` | Uploads a state file. |

**Important:** Be careful while using state commands because incorrect changes can affect infrastructure management.

---

## Q22. How does Terraform handle Dependencies? What is Implicit vs Explicit Dependency?

**Answer:**

Terraform automatically identifies dependencies between resources and creates them in the correct order.

There are two types of dependencies:

**1. Implicit Dependency:**

When one resource references another resource's attribute, Terraform automatically understands the dependency.

Example:

```hcl
resource "aws_subnet" "a" {
  vpc_id = aws_vpc.main.id
}
```

Here, the subnet depends on the VPC because it references the VPC ID.

Terraform automatically creates the VPC first and then creates the subnet.

**2. Explicit Dependency:**

Sometimes Terraform cannot identify a dependency automatically. In that case, we use `depends_on`.

Example:

```hcl
depends_on = [aws_iam_role_policy.x]
```

This tells Terraform to create the IAM role policy before creating the dependent resource.

Terraform can also create independent resources in parallel.

**Cross Question: How can you see the Terraform dependency graph?**

**Answer:**

We can use the following command:

```bash
terraform graph
```

It generates the dependency graph in DOT format, which can be visualized using Graphviz.

---

## Q23. What is the difference between count and for_each? When do we use them?

**Answer:**

Both `count` and `for_each` are meta-arguments used to create multiple instances of the same resource.

**1. count:**

- Uses a number to create multiple resources.
- Identifies resources using index numbers like 0, 1, and 2.
- Useful when we need multiple similar resources or want to create a resource conditionally.

Example:

```hcl
count = var.create ? 1 : 0
```

**2. for_each:**

- Uses a map or set of strings.
- Identifies resources using unique keys.
- Useful when resources have different values or need to be managed independently.

**Example:**

```hcl
resource "aws_iam_user" "u" {
  for_each = toset(["asha", "ravi", "john"])
  name     = each.key
}
```

**Cross Question: Why is for_each safer than count?**

**Answer:**

With `count`, resources are identified using index numbers. If we remove an item from the middle of a list, the index numbers of the remaining items may change. This can cause unnecessary resource replacement.

With `for_each`, every resource has its own key. Removing one item generally affects only that particular resource.

---

## Q24. What are Meta-Arguments in Terraform?

**Answer:**

Meta-arguments are special arguments provided by Terraform that help us control how resources are created and managed.

The important meta-arguments are:

- `depends_on` – Defines dependencies between resources.
- `count` – Creates multiple instances of a resource.
- `for_each` – Creates multiple resources using a map or set.
- `provider` – Specifies which provider configuration to use.
- `lifecycle` – Controls the lifecycle behavior of a resource.

---

## Q25. Explain the Lifecycle Block in Terraform.

**Answer:**

The lifecycle block is used to control how Terraform creates, updates, and deletes resources.

It provides different lifecycle rules:

**1. create_before_destroy**

Creates the new resource first and then deletes the old resource. This can help reduce downtime.

**2. prevent_destroy**

Prevents Terraform from destroying a resource. It is useful for protecting important resources like production databases.

**3. ignore_changes**

Tells Terraform to ignore changes made to specific resource attributes outside Terraform.

**4. replace_triggered_by**

Forces a resource to be replaced when another specified resource or resource attribute changes.

**Example:**

```hcl
lifecycle {
  prevent_destroy       = true
  ignore_changes        = [tags]
  create_before_destroy = true
}
```

---

## Q26. What are Provisioners in Terraform? Should we use them?

**Answer:**

Provisioners are used to execute scripts or commands during resource creation or destruction.

Terraform supports three main provisioners:

- **local-exec:** Executes commands on the machine where Terraform is running.
- **remote-exec:** Executes commands on a remote resource using SSH or WinRM.
- **file:** Copies files from the local machine to a remote resource.

**Should we use Provisioners?**

HashiCorp recommends using provisioners only as a last resort because Terraform cannot properly track what a script has done, and handling failures or retries can be difficult.

Instead, we should prefer:

- User Data
- Custom AMIs using Packer
- Ansible

---

## Q27. What are Modules in Terraform? Why do we use them?

**Answer:**

A module is a collection of Terraform configuration files stored in a folder.

We can reuse these modules in different Terraform projects, just like calling a function in programming.

There are two main types of modules:

- **Root Module:** The main Terraform configuration from which we run commands.
- **Child Module:** A module called by another module.

**Benefits of Modules:**

- Code reusability.
- Consistency across environments.
- Less code duplication.
- Easier maintenance and testing.

**Modules use:**
- Variables as inputs.
- Outputs to return values.

Modules can be sourced from local folders, Git repositories, or the Terraform Registry. We can specify a version when using registry modules.

**Example:**

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
  cidr    = "10.0.0.0/16"
}
```

**Accessing Module Output:**

```hcl
module.vpc.vpc_id
```

---

## Q28. What is the Terraform Registry?

**Answer:**

Terraform Registry is a public platform where we can find and download ready-made Terraform providers and modules.

It helps us reuse existing configurations instead of writing everything from scratch.

We can find providers and modules for AWS, Azure, GCP, and many other platforms.

The public registry is available at `registry.terraform.io`.

Companies can also use private registries through HCP Terraform or Terraform Enterprise to share internal modules.

---

## Q29. What are Workspaces in Terraform?

**Answer:**

Terraform workspaces allow us to use the same configuration with multiple separate state files.

By default, Terraform creates a workspace named `default`.

We can create and manage workspaces using the following commands:

```bash
terraform workspace new dev
terraform workspace select dev
terraform workspace list
```

We can also access the current workspace name inside Terraform code using:

```hcl
terraform.workspace
```

**Important Limitation:**

Workspaces use the same configuration and backend, but maintain separate state files.

They can be easy to mix up, especially when managing production environments.

For better production isolation, many teams prefer separate folders and state files for different environments.

---

## Q30. What is Terraform Import?

**Answer:**

Terraform Import is used to bring existing infrastructure, which was created manually or outside Terraform, under Terraform management.

For example, if an S3 bucket already exists in AWS, we can import it into Terraform.

We must still write the corresponding resource block in our Terraform configuration.

**Older Method:**

```bash
terraform import aws_s3_bucket.logs my-logs-bucket
```

**Newer Method (Terraform 1.5+):**

We can use an import block inside the Terraform configuration.

```hcl
import {
  to = aws_s3_bucket.logs
  id = "my-logs-bucket"
}
```

The import block allows us to review the import through `terraform plan`. Terraform can also generate resource configuration using `-generate-config-out`.

---

## Q31. How do you force a Resource to be Recreated? (Taint)

**Answer:**

Sometimes we need to recreate a resource even when there are no changes in the configuration.

The modern way to do this is by using the `-replace` option with Terraform apply.

**Example:**

```bash
terraform apply -replace="aws_instance.web"
```

This tells Terraform to destroy the existing resource and create it again.

Earlier, we used the `terraform taint` command to mark a resource for replacement. However, this command is now deprecated.

---

## Q32. What is Configuration Drift? How does Terraform detect it?

**Answer:**

Configuration drift happens when the actual infrastructure is different from what is defined in Terraform configuration or stored in the state file.

For example, if someone manually changes an EC2 instance or modifies a security group from the AWS console, it can create configuration drift.

**How does Terraform detect it?**

Terraform checks the actual infrastructure during `terraform plan` and compares it with the configuration and state.

It shows the differences between the expected and actual infrastructure.

**Important Commands:**

```bash
terraform plan
```

Checks the infrastructure and shows detected changes.

```bash
terraform plan -refresh-only
```

Shows changes in the actual infrastructure without proposing normal configuration changes.

```bash
terraform apply -refresh-only
```

Updates the state file to match the actual infrastructure without changing the infrastructure itself.

**Note:** The older `terraform refresh` command is deprecated.

---

## Q33. What are Functions, Conditionals, For Expressions, and Dynamic Blocks in Terraform?

**Answer:**

Terraform provides different features to make configuration files more flexible and reusable.

**1. Functions:**

Terraform has built-in functions that help us perform operations on values.

Some commonly used functions are:

- `length`
- `join`
- `lookup`
- `merge`
- `element`
- `file`
- `templatefile`
- `cidrsubnet`
- `toset`

We can test Terraform functions using:

```bash
terraform console
```

**2. Conditionals:**

Conditionals allow us to select a value based on a condition.

Syntax:

```hcl
condition ? true_value : false_value
```

**3. For Expressions:**

For expressions are used to create a new list or map from an existing collection.

Example:

```hcl
[for s in var.names : upper(s)]
```

This converts each name into uppercase.

**4. Dynamic Blocks:**

Dynamic blocks are used to generate repeated nested blocks automatically.

For example, if we have multiple security group ingress rules, we can generate them using a dynamic block.

**Example:**

```hcl
dynamic "ingress" {
  for_each = var.ports

  content {
    from_port   = ingress.value
    to_port     = ingress.value
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]
  }
}
```

---

## Q34. How do Version Constraints Work? What is the Lock File?

**Answer:**

Terraform uses version constraints to control which Terraform and provider versions are allowed in a project.

We use:

- `required_version` to define the Terraform version requirement.
- `required_providers` to define provider version requirements.

**Common Version Operators:**

| Operator | Meaning |
|---|---|
| `=` | Exact version |
| `>=` | Minimum version |
| `~>` | Allows compatible versions within the specified range |

For example:

```hcl
version = "~> 5.0"
```

This allows compatible 5.x versions but does not allow version 6.0 or higher.

**What is .terraform.lock.hcl?**

The `.terraform.lock.hcl` file stores the exact provider versions selected by Terraform along with their checksums.

It ensures that team members and CI/CD pipelines use consistent provider versions.

**Important Points:**

- We should commit `.terraform.lock.hcl` to Git.
- We can update provider versions using:

```bash
terraform init -upgrade
```

---

## Q35. What is a Provider Alias in Terraform?

**Answer:**

A provider alias allows us to use the same provider multiple times with different configurations.

For example, if we want to deploy resources in two different AWS regions or accounts, we can define multiple AWS provider configurations using aliases.

**Example:**

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "mumbai"
  region = "ap-south-1"
}
```

Now we can use the Mumbai provider for a specific resource.

```hcl
resource "aws_s3_bucket" "b" {
  provider = aws.mumbai
  bucket   = "demo-b"
}
```

Here, `aws.mumbai` tells Terraform to use the AWS provider configured for the Mumbai region.

---

## Q36. How do you Handle Secrets in Terraform?

**Answer:**

We should handle secrets carefully in Terraform because sensitive information like passwords, API keys, and database credentials should not be exposed.

Some common ways to handle secrets are:

1. Use `sensitive = true` for variables and outputs to hide their values in normal CLI output.
2. Never hardcode passwords or API keys in Terraform configuration files.
3. Never commit secret `.tfvars` files to Git.
4. Pass secrets using environment variables like `TF_VAR_` or CI/CD secret management.
5. Retrieve secrets from services like AWS Secrets Manager, AWS SSM Parameter Store, or HashiCorp Vault.

**Important Point:**

Even if we mark a variable as sensitive, its value can still be stored in the Terraform state file.

So, we should encrypt the remote backend and restrict access to the state file.

---

## Q37. What is terraform_remote_state?

**Answer:**

`terraform_remote_state` is a data source used to read output values from another Terraform configuration's state file.

For example, if one Terraform project creates a VPC and another project creates an application, the application project can read the VPC ID from the network project's remote state.

**Example:**

```hcl
data "terraform_remote_state" "net" {
  backend = "s3"

  config = {
    bucket = "my-tf-state"
    key    = "prod/network.tfstate"
    region = "ap-south-1"
  }
}
```

**Accessing the VPC ID:**

```hcl
data.terraform_remote_state.net.outputs.vpc_id
```

**Alternative:**

Instead of using remote state, we can also use normal data sources or store resource IDs in AWS SSM Parameter Store.

---

## Q38. How do you Debug Terraform Issues?

**Answer:**

We can use different Terraform commands and debugging options to identify and troubleshoot issues.

**Important Commands:**

| Command | Purpose |
|---|---|
| `TF_LOG=DEBUG` | Enables detailed Terraform logs. |
| `TF_LOG_PATH=log.txt` | Saves debug logs into a file when logging is enabled. |
| `terraform validate` | Checks configuration errors. |
| `terraform console` | Helps test Terraform expressions and functions. |
| `terraform show` | Displays the current state or a saved plan. |
| `terraform state show` | Displays details of a specific resource. |
| `terraform graph` | Displays the resource dependency graph. |

We should also carefully review the Terraform plan, especially when it shows that a resource will be replaced.

---

## Q39. What is a Moved Block in Terraform?

**Answer:**

A moved block is used when we rename or move a resource in Terraform configuration.

It tells Terraform that the resource has only changed its address and should not be destroyed and recreated.

It is a safer and more reviewable approach than manually using the `terraform state mv` command.

**Example:**

```hcl
moved {
  from = aws_instance.web
  to   = aws_instance.app
}
```

Here, Terraform understands that `aws_instance.web` has been renamed to `aws_instance.app` and moves the resource address in the state.

---

## Q40. What is HCP Terraform (Terraform Cloud) and Sentinel?

**Answer:**

**HCP Terraform** is HashiCorp's managed service used to manage Terraform infrastructure and team workflows.

It provides features like:

- Remote state storage.
- State locking.
- Remote Terraform runs.
- Team access control.
- Private module registry.
- Version control system (VCS) integration.

**What is Sentinel?**

Sentinel is a Policy as Code framework used to enforce rules before Terraform applies infrastructure changes.

For example:
- Prevent creating public S3 buckets.
- Allow only approved EC2 instance types.
- Enforce company security policies.

OPA (Open Policy Agent) is another policy-as-code tool that can be used for similar purposes.

---

## Q41. What are null_resource and terraform_data?

**Answer:**

`null_resource` and `terraform_data` are Terraform resources that do not create actual infrastructure in the cloud.

They can be used to store values, track changes through triggers, or execute provisioners.

**null_resource:**

It was commonly used to run provisioners or trigger actions when certain values changed.

**terraform_data:**

It is a newer built-in Terraform resource that provides similar functionality without requiring an additional provider.

It can be used as a modern alternative to `null_resource` in many use cases.

---

## Q42. What is the Difference Between Terraform and Terragrunt?

**Answer:**

Terraform is an Infrastructure as Code tool used to create and manage infrastructure.

Terragrunt is a wrapper around Terraform that helps reduce code duplication and manage multiple Terraform configurations more easily.

**Main Differences:**

| Feature | Terraform | Terragrunt |
|---|---|---|
| Purpose | Infrastructure as Code | Simplifies Terraform management |
| Code Reusability | Uses Terraform modules | Helps reduce repeated configuration |
| Backend Configuration | Configured in Terraform | Can reuse backend configuration |
| Dependencies | Supports resource dependencies | Helps manage dependencies between separate stacks |
| Multiple Environments | Can manage multiple environments | Helps manage multiple environment configurations |

**In simple words:**

Terraform is used to create and manage infrastructure, while Terragrunt makes it easier to manage large Terraform projects by reducing repetition and organizing multiple configurations.

