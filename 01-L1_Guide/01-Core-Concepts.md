
# Terraform Interview Questions and Answers – L1

## Q1. What is Terraform?

**Answer:**

Terraform is an open-source Infrastructure as Code (IaC) tool developed by HashiCorp.

It allows us to define infrastructure like servers, networks, databases, and DNS using configuration files.

Terraform communicates with cloud providers through their APIs and creates, updates, or deletes infrastructure based on our configuration.

## Q2. What is Infrastructure as Code (IaC) and why do we use it?

**Answer:**

Infrastructure as Code (IaC) means managing and creating infrastructure using code instead of manually creating it through a cloud console.

**Benefits of IaC:**

- **Repeatable:** We can create the same infrastructure in Dev, Test, and Production environments.
- **Version Control:** We can store infrastructure code in Git and track every change.
- **Faster and Reliable:** It reduces manual work and human errors.
- **Easy Recovery:** We can recreate the infrastructure whenever required using the same code.
- **Documentation:** Infrastructure code also works as documentation.

---

## Q3. What is Declarative vs Imperative? Which approach does Terraform follow?

**Answer:**

Terraform follows a **Declarative approach**.

In a declarative approach, we only define what infrastructure we need, not how to create it.

For example, if we need 3 servers, we simply define 3 servers in our configuration. Terraform automatically decides the steps required to create them.

In an imperative approach, we need to define each step manually, like creating a server, configuring it, and handling errors.

**Cross Question: Is Terraform idempotent?**

**Answer:**

Yes, Terraform is idempotent. It means if we run Terraform apply again without making any changes to the configuration, it will not make unnecessary changes to the infrastructure.

It will show **No changes**.

---

## Q4. What is the difference between Terraform, CloudFormation, and Ansible?

**Answer:**

Terraform and CloudFormation are mainly used for infrastructure provisioning, whereas Ansible is mainly used for configuration management.

| Feature | Terraform | CloudFormation | Ansible |
|---|---|---|---|
| Cloud Support | Multi-cloud | AWS only | Multiple platforms |
| Language | HCL | JSON / YAML | YAML |
| Main Use | Infrastructure Provisioning | AWS Infrastructure Provisioning | Configuration Management |
| State | State file | Managed by AWS stacks | Mostly stateless |
| Approach | Declarative | Declarative | Mostly procedural |

**Cross Question: What is Mutable vs Immutable Infrastructure?**

**Answer:**

Mutable infrastructure means making changes to existing servers, such as installing or updating software.

Immutable infrastructure means replacing the existing server with a new one instead of modifying it.

Terraform generally supports immutable infrastructure when certain changes require resource replacement, although many changes can also happen in place.

---

## Q5. What is HCL?

**Answer:**

HCL stands for **HashiCorp Configuration Language**.

It is the language used to write Terraform configuration files. These files usually have a `.tf` extension.

HCL is simple and human-readable, which makes it easy to define infrastructure.

**Example:**

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0abc1234"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

**Here:**
- `resource` defines the resource block.
- `aws_instance` is the resource type.
- `web` is the local resource name.
- `ami` and `instance_type` are arguments.

---

## Q6. What is a Provider in Terraform?

**Answer:**

A provider is a plugin that allows Terraform to communicate with different platforms and cloud providers like AWS, Azure, GCP, and Kubernetes.

For example, if we want to create an EC2 instance in AWS, we need the AWS provider.

Terraform downloads the required providers when we run `terraform init`.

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

provider "aws" {
  region = "ap-south-1"
}
```

Here, we are telling Terraform to use the AWS provider and deploy resources in the Mumbai region.

---

## Q7. What is a Resource in Terraform?

**Answer:**

A resource is a basic component of infrastructure that we create and manage using Terraform.

For example, EC2 instances, S3 buckets, VPCs, and IAM roles are resources.

We define a resource using the following syntax:

```hcl
resource "TYPE" "NAME" {
  # Configuration
}
```

**Example:**

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0abc1234"
  instance_type = "t3.micro"
}
```

**Here:**
- `aws_instance` is the resource type.
- `web` is the resource name.

We can refer to this resource elsewhere using `aws_instance.web` and access its attributes, such as `aws_instance.web.id`.

---

## Q8. Explain the Terraform workflow (Write, Init, Plan, Apply, Destroy).

**Answer:**

Terraform follows a simple workflow to create and manage infrastructure.

1. **Write:** Write the infrastructure configuration in `.tf` files.
2. **Init:** Run `terraform init` to download providers and modules and initialize the backend.
3. **Plan:** Run `terraform plan` to check what changes Terraform will make.
4. **Apply:** Run `terraform apply` to create or update the infrastructure.
5. **Destroy:** Run `terraform destroy` to delete the infrastructure managed by the configuration.

---

## Q9. What does terraform init do? When do you run it again?

**Answer:**

`terraform init` is the first command we run when starting a Terraform project.

It performs the following tasks:

1. Downloads the required providers.
2. Downloads the required modules.
3. Initializes the backend where the state file is stored.
4. Creates the `.terraform` directory and `.terraform.lock.hcl` file.

We can run this command multiple times safely.

**We need to run it again when:**
- We add a new provider.
- We add or change a module.
- We change the backend configuration.

---

## Q10. What is the difference between terraform plan and terraform apply?

**Answer:**

`terraform plan` shows the changes Terraform is going to make to the infrastructure. It does not make any actual changes.

`terraform apply` executes those changes and creates, updates, or deletes the infrastructure.

**Example:**

```bash
terraform plan
terraform apply
```

**Best Practice in CI/CD Pipelines:**

We can save the execution plan and apply the same reviewed plan.

```bash
terraform plan -out=tfplan
terraform apply tfplan
```

**Cross Question: What do the symbols in Terraform plan mean?**

**Answer:**

- `+` : Create a new resource.
- `-` : Destroy an existing resource.
- `~` : Update an existing resource.
- `-/+` : Destroy the existing resource and create it again.

---

## Q11. What is the difference between terraform fmt, validate, and plan?

**Answer:**

These are three commonly used Terraform commands.

| Command | Purpose |
|---|---|
| `terraform fmt` | Formats the Terraform code properly. |
| `terraform validate` | Checks the configuration for syntax and configuration errors. |
| `terraform plan` | Shows the changes Terraform will make to the infrastructure. |

**Additional Points:**

- `terraform fmt -check` checks whether the code is properly formatted without modifying it. It is useful in CI/CD pipelines.
- `terraform validate` does not require cloud credentials or actual cloud infrastructure.
- `terraform plan` needs the required provider configuration and credentials to check the real infrastructure.

---

## Q12. What is the usual file structure of a Terraform project?

**Answer:**

A Terraform project contains different `.tf` files to organize the configuration.

Terraform reads all `.tf` files in the same directory and treats them as a single configuration.

**Commonly used files:**

| File Name | Purpose |
|---|---|
| `main.tf` | Contains the main resource configurations. |
| `variables.tf` | Defines input variables. |
| `outputs.tf` | Defines output values. |
| `providers.tf` | Contains provider configurations. |
| `versions.tf` | Defines Terraform and provider version requirements. |
| `terraform.tfvars` | Contains variable values. |

We also use a `.gitignore` file to avoid committing unnecessary or sensitive files like:

- `.terraform/`
- `*.tfstate*`
- Secret `.tfvars` files.

---

## Q13. Explain Terraform Architecture in simple words.

**Answer:**

Terraform architecture mainly consists of Terraform Core, Providers, Configuration Files, and State Files.

- **Terraform Core:** It reads the configuration and state files, creates a dependency graph, and decides what changes are required.
- **Providers:** They communicate with cloud platforms through APIs and perform the required actions.
- **Configuration Files:** They define the infrastructure we want to create.
- **State File:** It stores information about the infrastructure managed by Terraform.

**Simple Workflow:**

```text
Configuration Files + State File
              |
              v
        Terraform Core
              |
              v
       Execution Plan
              |
              v
           Provider
              |
              v
          Cloud API
              |
              v
       Updated State File
```

In simple words, Terraform Core decides what needs to be done, and the provider communicates with the cloud platform to make those changes.
