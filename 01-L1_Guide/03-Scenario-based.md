
# Terraform Interview Scenarios and Practical Questions

## S1. Someone changed a Security Group manually in the AWS console. What happens on the next plan/apply?

**Answer:**

This situation is called **Configuration Drift**.

When we run `terraform plan`, Terraform checks the actual infrastructure and compares it with the configuration.

If someone manually changes a security group in AWS, Terraform detects the difference and shows the required changes in the plan.

When we run `terraform apply`, Terraform tries to bring the infrastructure back to the configuration defined in our code.

**What I would do:**

1. Run `terraform plan` and check the changes.
2. If the manual change was incorrect, run `terraform apply` to restore the original configuration.
3. If the manual change was required, update the Terraform code accordingly and run the plan again.
4. To prevent this, restrict manual console access and use AWS CloudTrail and AWS Config alerts.

---

## S2. The Terraform State File was deleted or lost. What do you do?

**Answer:**

If the Terraform state file is lost, Terraform loses track of the infrastructure it manages.

It may think that no resources exist and try to create them again, which can cause duplicate resources or errors.

**What I would do:**

1. First, try to restore the state file from S3 versioning, backups, or HCP Terraform state history.
2. If the state file cannot be recovered, import the existing resources using Terraform import or import blocks.
3. Run `terraform plan` and update the configuration until it shows no unwanted changes.
4. To prevent this, use a remote backend with versioning, encryption, and restricted access.

**Important:** Never run `terraform apply` without checking the plan after rebuilding the state.

---

## S3. Apply fails with "Error acquiring the state lock". What do you do?

**Answer:**

This error means Terraform cannot acquire the state lock.

It usually happens when another user or process is already running Terraform, or a previous Terraform operation failed and left a stale lock.

**What I would do:**

1. First, check whether another Terraform apply is currently running.
2. If another operation is running, wait for it to complete.
3. If the lock is stale, use the `terraform force-unlock` command with the lock ID shown in the error.
4. If we are using S3 with DynamoDB locking, we can also check the lock entry in the DynamoDB table.
5. After unlocking, run `terraform plan` again to verify the state.

**Command:**

```bash
terraform force-unlock LOCK_ID
```

**Important:** Never force-unlock without confirming that no other Terraform operation is running.

---

## S4. You renamed a resource in code (aws_instance.web to aws_instance.app). Plan shows destroy and create. How do you avoid that?

**Answer:**

When we rename a resource, Terraform considers it a new resource because its address has changed.

It thinks the old resource should be deleted and a new resource should be created.

To avoid this, we can use a **moved block** or the `terraform state mv` command.

**Preferred Method: Moved Block**

```hcl
moved {
  from = aws_instance.web
  to   = aws_instance.app
}
```

**Alternative Method:**

```bash
terraform state mv aws_instance.web aws_instance.app
```

After this, run `terraform plan` again and verify that Terraform does not unnecessarily destroy and recreate the resource.

---

## S5. A team created 20 resources manually in the console. Management wants them under Terraform. How?

**Answer:**

We can bring the existing infrastructure under Terraform management using **Terraform Import**.

**Steps:**

1. First, write Terraform resource blocks for the existing resources.
2. Import each resource into Terraform state using `terraform import` or import blocks.
3. Use `-generate-config-out` to help generate Terraform configuration.
4. Run `terraform plan` and compare the configuration with the actual infrastructure.
5. Update the code until the plan shows no unwanted changes.
6. Import resources in small groups to make the process easier.

**Important:** Do not apply changes before checking the plan carefully, because Terraform might modify existing live resources.

---

## S6. How do you use the same Terraform code for Dev, Stage, and Prod?

**Answer:**

We can use the same Terraform code for multiple environments by keeping environment-specific values in variables.

There are three common approaches:

**1. Separate tfvars Files:**

Create different variable files for each environment.

```text
dev.tfvars
stage.tfvars
prod.tfvars
```

Run Terraform using:

```bash
terraform plan -var-file="dev.tfvars"
terraform plan -var-file="prod.tfvars"
```

We should also use a separate state key for each environment.

**2. Separate Folders with Shared Modules:**

Create separate folders for Dev, Stage, and Production and reuse common Terraform modules.

This provides better isolation and is commonly used in production environments.

**3. Workspaces:**

Terraform workspaces allow us to use the same configuration with separate state files.

They are useful for simpler environments but can be risky for production if not managed carefully.

**Best Practice:**

Use separate state files and preferably separate AWS accounts for each environment so that changes in Dev cannot accidentally affect Production.

---

## S7. How do you protect a Production Database from accidental deletion?

**Answer:**

We can use multiple protection layers to prevent accidental deletion of a production database.

**1. Terraform Lifecycle:**

Use `prevent_destroy = true` in the lifecycle block.

```hcl
lifecycle {
  prevent_destroy = true
}
```

**2. AWS RDS Deletion Protection:**

Enable `deletion_protection = true` on the RDS instance.

**3. Final Snapshot:**

Enable a final snapshot before deleting the database.

**4. IAM Permissions:**

Restrict permissions so that only authorized users can perform Terraform apply operations.

**5. CI/CD Approval:**

Require pull request reviews and manual approval before applying plans that contain resource destruction.

**6. Backups:**

Maintain regular database backups and versioned Terraform state.

---

## S8. You have a list of 3 subnets created with count. You remove the middle one and Terraform wants to recreate the last one. Why and how do you fix it?

**Answer:**

This happens because `count` identifies resources using index numbers like 0, 1, and 2.

When we remove the middle item, the index numbers of the remaining items can change.

Terraform may then consider the last subnet a different resource and try to recreate it.

**Solution:**

Use `for_each` instead of `count`.

`for_each` identifies resources using unique keys, so removing one item does not change the identity of other resources.

When migrating existing resources from `count` to `for_each`, use moved blocks or `terraform state mv` to avoid unnecessary recreation.

---

## S9. Apply failed halfway. Some resources got created, but some did not. What now?

**Answer:**

Terraform does not automatically roll back resources if an apply operation fails.

The resources that were successfully created are generally recorded in the state file.

**What I would do:**

1. First, check the error message to understand why the apply failed.
2. Fix the issue, such as permission problems, quota limits, incorrect values, or dependency issues.
3. Run `terraform apply` again.
4. Terraform checks the existing state and creates or updates only the remaining resources that are required.
5. If a resource was created in the cloud but was not recorded in the state file, import that resource.

**Important:** Use `-target` only in emergency situations, not as a regular practice.

---

## S10. A developer committed a Database Password and the tfstate file to Git. What do you do?

**Answer:**

This is a security issue because the database password and Terraform state file may contain sensitive information.

**What I would do:**

1. **Rotate the Password:** Immediately change the database password because it should be treated as leaked.
2. **Remove Sensitive Files:** Remove the files from Git history using tools like `git filter-repo` or BFG.
3. **Update .gitignore:** Add state files and secret variable files to `.gitignore`.
4. **Secure State:** Move the Terraform state to an encrypted remote backend.
5. **Manage Secrets:** Use AWS Secrets Manager, Vault, or CI/CD environment variables to manage secrets.
6. **Enable Secret Scanning:** Use GitHub Secret Scanning or pre-commit checks to detect accidental secret commits.

**Important:** Simply deleting a file from the latest Git commit does not remove it from the previous Git history.

---

## S11. Five Engineers need to work on the same infrastructure. How do you set it up?

**Answer:**

For team collaboration, I would use a remote backend and a proper Git-based workflow.

**My approach would be:**

1. **Remote Backend:** Use AWS S3 with versioning, encryption, and state locking so everyone works with shared state.
2. **Git:** Store Terraform code in Git and use pull requests for code reviews.
3. **CI/CD Pipeline:** Run `terraform fmt`, `terraform validate`, and `terraform plan` whenever a pull request is created.
4. **Approval:** Allow Terraform apply only after the required approval and merge.
5. **IAM Roles:** Provide access using IAM roles with least privilege.
6. **Version Control:** Pin provider versions and commit `.terraform.lock.hcl`.
7. **Modules:** Use reusable modules to maintain consistency.

**Best Practice:** Nobody should directly run production apply from their local machine. Production changes should go through the approved CI/CD pipeline.

---

## S12. Plan shows an EC2 instance will be replaced (-/+) even though you changed only a small thing. Why?

**Answer:**

Some EC2 instance attributes cannot be changed directly after creation.

For example, changes to the AMI, subnet, or availability zone may require Terraform to replace the instance.

Terraform shows `-/+` when it needs to destroy the existing resource and create a new one.

**What I would do:**

1. Carefully read the plan and identify which attribute is causing the replacement.
2. If the change is required, allow Terraform to replace the resource.
3. Use `create_before_destroy` to reduce downtime where supported.
4. If the change is not required, revert it.
5. Use `ignore_changes` only when an attribute should not be managed by Terraform.
6. Take a backup or snapshot before replacing stateful resources.

---

## S13. An Auto Scaling Group's desired_capacity keeps being reset by Terraform after scaling events. How do you fix it?

**Answer:**

This happens because the Auto Scaling Group changes its desired capacity automatically based on scaling events.

Terraform detects this as configuration drift and tries to bring the value back to the one defined in the configuration.

To prevent Terraform from overwriting the value managed by the autoscaler, we can use `ignore_changes` in the lifecycle block.

**Example:**

```hcl
lifecycle {
  ignore_changes = [desired_capacity]
}
```

Now Terraform will ignore changes to `desired_capacity` made outside Terraform.

---

## S14. Replacing a resource fails because the new one has the same unique name as the old one. How do you fix it?

**Answer:**

This happens when the new resource needs the same unique name as the existing resource.

For example, a security group or load balancer may not allow two resources with the same name.

By default, Terraform may try to delete the old resource before creating the new one.

**Solution:**

Use `create_before_destroy = true` along with `name_prefix` or a random suffix.

**Example:**

```hcl
lifecycle {
  create_before_destroy = true
}
```

This allows Terraform to create the new resource first and delete the old one afterward, provided the new resource has a different unique name.

---

## S15. The App Team needs the VPC ID and Subnet IDs created by the Network Team using Terraform. How?

**Answer:**

The Network Team can expose the VPC ID and subnet IDs using Terraform outputs.

The App Team can access these values in three ways:

**1. Using terraform_remote_state:**

The App Team can read outputs from the Network Team's remote state file.

**2. Using Data Sources:**

The App Team can look up existing VPCs and subnets using normal Terraform data sources based on their IDs or tags.

**3. Using AWS SSM Parameter Store:**

The Network Team can store resource IDs in SSM Parameter Store, and the App Team can retrieve them when required.

**Best Practice:**

Data sources or SSM Parameter Store can provide looser coupling between teams and avoid giving the App Team access to another team's entire Terraform state.

---

## S16. State is huge, plans take 20 minutes, and every change feels risky. What do you do?

**Answer:**

When the Terraform state becomes too large, planning and applying changes can become slow and risky.

To solve this, I would divide the infrastructure into smaller and separate state files.

**My approach would be:**

1. Split infrastructure by components or layers, such as Network, Security, Database, and Application.
2. Maintain separate state files for different environments.
3. Use outputs and data sources to share information between configurations.
4. Use Terraform modules to avoid code duplication.
5. Keep each Terraform configuration responsible for a smaller part of the infrastructure.

**Temporary Solution:**

Commands like `-target` or `-refresh=false` may help in specific emergency situations, but they should not be used as regular practices.

---

## S17. Design a CI/CD Pipeline for Terraform.

**Answer:**

I would design a Terraform CI/CD pipeline with separate stages for validation, planning, approval, and deployment.

**Pipeline Flow:**

**1. Pull Request Stage:**

Whenever a developer creates a pull request, the pipeline runs:

- `terraform fmt -check` – Checks code formatting.
- `terraform validate` – Checks Terraform configuration.
- TFLint – Checks Terraform code quality.
- tfsec or Checkov – Scans for security issues.
- `terraform plan -out=tfplan` – Generates the execution plan.
- Posts the plan as a pull request comment for review.

**2. Review and Approval:**

The team reviews the plan and approves the changes.

Production changes, especially those involving resource destruction, should require manual approval.

**3. Apply Stage:**

After the pull request is merged, the pipeline applies the previously reviewed plan.

```bash
terraform apply tfplan
```

The pipeline should use an IAM role through OIDC instead of storing long-lived AWS access keys.

**4. Additional Best Practices:**

- Use remote state with locking.
- Pin Terraform and provider versions.
- Send pipeline notifications.
- Schedule regular drift checks.

---

## S18. A new Provider Version broke your code after a teammate ran init. How do you prevent it?

**Answer:**

This can happen when Terraform downloads a newer provider version that introduces changes or breaks compatibility with the existing configuration.

To prevent this, we should manage provider versions properly.

**What I would do:**

1. Define provider version constraints inside `required_providers`.
2. Commit the `.terraform.lock.hcl` file to Git.
3. Avoid upgrading provider versions without testing.
4. Use `terraform init -upgrade` only when we intentionally want to upgrade providers.
5. Test the new provider version in the Dev environment before using it in Production.
6. Check the provider changelog for breaking changes.

**Example:**

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

---

## S19. A bad change went to Production. How do you roll back?

**Answer:**

Terraform does not provide a direct rollback button.

We can roll back infrastructure changes by reverting the Git commit or restoring the previous variable values and running Terraform apply again.

**What I would do:**

1. Identify the bad change.
2. Revert the Git commit or restore the previous configuration.
3. Run `terraform plan` to review the rollback changes.
4. After approval, run `terraform apply` to bring the infrastructure back to its previous configuration.

**Important Points:**

- Deleted data cannot automatically be recovered, so we should maintain database backups.
- Use `prevent_destroy` for important resources.
- If the state file is corrupted, restore a previous version from S3 versioning.

---

## S20. You must deploy the same resources in two regions or two AWS accounts. How?

**Answer:**

We can use **Provider Aliases** to deploy resources in multiple AWS regions or accounts.

For example, we can configure one AWS provider for the Mumbai region and another for the US region.

For different AWS accounts, we can also use `assume_role`.

We can pass the required provider configuration to modules using the `providers` argument.

**Example:**

```hcl
provider "aws" {
  alias  = "mumbai"
  region = "ap-south-1"
}

provider "aws" {
  alias  = "us"
  region = "us-east-1"
}
```

We can call the same module with different provider configurations.

**Example:**

```hcl
module "vpc_mumbai" {
  source = "./modules/vpc"

  providers = {
    aws = aws.mumbai
  }
}

module "vpc_us" {
  source = "./modules/vpc"

  providers = {
    aws = aws.us
  }
}
```

---

## S21. You need to create Subnets from a list of CIDRs, one per Availability Zone. How?

**Answer:**

We can use `for_each` to create multiple subnets from a map of CIDR blocks.

Each subnet gets a unique key, which makes it easier to manage them independently.

We can also use `count` with indexes, but `for_each` is generally more suitable when each subnet has its own key.

**Example:**

```hcl
variable "subnets" {
  default = {
    a = "10.0.1.0/24"
    b = "10.0.2.0/24"
  }
}

resource "aws_subnet" "s" {
  for_each = var.subnets

  vpc_id     = aws_vpc.main.id
  cidr_block = each.value

  tags = {
    Name = "subnet-${each.key}"
  }
}
```

Here:
- `for_each` creates a subnet for every entry in the map.
- `each.key` gives the subnet key.
- `each.value` gives the CIDR block.

---

## S22. How do you delete only one resource, or stop managing it without deleting it?

**Answer:**

There are two different situations.

**1. Delete the Resource:**

We can remove the resource block from the Terraform configuration and run `terraform apply`.

Alternatively, we can use:

```bash
terraform destroy -target=aws_instance.web
```

This targets a specific resource for destruction, but we should use targeted operations carefully.

**2. Stop Managing the Resource Without Deleting It:**

If we want Terraform to stop managing a resource but keep it running in AWS, we can use:

```bash
terraform state rm aws_instance.web
```

We should also remove the resource block from the configuration or use a `removed` block with `destroy = false`.

**Important:** `terraform state rm` removes the resource from Terraform state but does not delete the actual resource.

---

## S23. A Resource needs something that Terraform cannot identify as a dependency. What do you do?

**Answer:**

Sometimes Terraform cannot automatically identify dependencies between resources.

In such cases, we can use the `depends_on` meta-argument to define an explicit dependency.

For example, an EC2 instance may need an IAM policy attachment to be created before it starts.

**Example:**

```hcl
depends_on = [
  aws_iam_role_policy_attachment.example
]
```

This tells Terraform to create the IAM policy attachment before creating the dependent resource.

---

## S24. The same values (Region, AMI, Tags, CIDRs) are hardcoded in many places. How do you clean it up?

**Answer:**

If the same values are hardcoded in multiple places, it makes the Terraform code difficult to maintain.

We can improve the code using variables, locals, modules, and data sources.

**My approach would be:**

1. **Variables:** Move environment-specific values like region, AMI, and CIDRs into variables.
2. **Locals:** Use locals for common values like tags and repeated expressions.
3. **Modules:** Create reusable modules for repeated infrastructure configurations.
4. **Data Sources:** Use data sources to fetch existing information like AMIs and VPCs.
5. **tfvars Files:** Maintain different variable values for Dev, Stage, and Production.

This makes the Terraform code reusable, clean, and easier to maintain.

---

## S25. Your company wants all teams to create S3 buckets using the same secure configuration. How?

**Answer:**

I would create a reusable Terraform module with all the required security configurations.

**My approach would be:**

1. Create a common S3 bucket module.
2. Enable encryption by default.
3. Enable versioning.
4. Block public access.
5. Configure logging and common tags.
6. Store the module in a private Terraform Registry or Git repository.
7. Ask all teams to use the same module with a pinned version.
8. Add policy checks using Sentinel, OPA, or Checkov in the CI/CD pipeline.

This ensures that all teams create S3 buckets using the same security standards and reduces configuration mistakes.
