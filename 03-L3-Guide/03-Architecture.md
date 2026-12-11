
# Terraform Interview Guide – L3

## Q19. Design a Terraform platform for a large company (100+ engineers, many AWS accounts). What are the building blocks?

A large Terraform platform needs the following building blocks:

**1. Account Foundation**
- Use AWS Organizations and Service Control Policies (SCPs) to manage multiple AWS accounts.
- Use Control Tower with Account Factory for Terraform, or a custom pipeline, to create new accounts.
- Apply a standard baseline module to every account.

**2. State Management and CI/CD Pipeline**
- Store Terraform state in central S3 buckets in a dedicated AWS account, or use HCP Terraform.
- Use OIDC roles for each account and environment.
- Create one reusable pipeline template for all repositories.
- Run `terraform plan` on pull requests and apply changes after merging, with approvals.

**3. Module Catalog**
- Maintain versioned, tested, and documented modules in a private registry.
- Include security defaults in modules.
- Assign an owner to each module.
- Follow semantic versioning and a deprecation policy.

**4. Security Guardrails**
- Use Policy as Code tools like OPA, Sentinel, and Checkov.
- Enforce tagging standards and cost checks.
- Use SCPs as an additional security layer.

**5. Self-Service**
- Provide templates and golden paths so development teams can request infrastructure without needing admin access.
- Use tools like service catalogs or scaffolders for self-service provisioning.

**6. Operations**
- Implement drift detection and maintain audit logs.
- Monitor platform metrics and maintain runbooks.
- Provide break-glass access for emergencies.
- Offer training and support to engineering teams.

---

## Q20. How do you design modules as a product (governance, versioning, contract)?

Treat every Terraform module as a product with clear ownership and rules.

- **Ownership:** Every module should have an owner or responsible team.
- **Public Contract:** Clearly define inputs, outputs, and supported Terraform and provider versions.
- **Changelog:** Maintain a changelog to track module changes.

**Semantic Versioning:**
- **Major version:** Used for breaking changes, such as renaming inputs or replacing resources.
- **Minor version:** Used when adding new optional features.
- **Patch version:** Used for bug fixes.

For breaking changes:
- Provide `moved` blocks and a migration guide.
- Support older major versions for a defined period.

**CI Testing for Each Module:**
- Run `terraform fmt` and `terraform validate`.
- Run TFLint and Checkov.
- Use `terraform test`.
- Test example deployments in a sandbox AWS account.

Consumers should pin module versions and upgrade them carefully. Tools like Renovate or Dependabot can automatically create pull requests for available updates.

---

## Q21. Module composition: What are good and bad patterns?

**Good Practices:**

- Create small and focused modules, with each module handling a specific responsibility.
- Keep root modules thin. They should mainly connect modules and pass variables.
- Use typed object inputs to define clear module interfaces.
- Use outputs as a contract between modules.
- Create wrapper or facade modules to apply company-specific defaults on top of community modules.
- Configure providers only in root modules.

**Bad Practices (Anti-Patterns):**

- Creating huge modules with too many variables, for example, 80 variables.
- Deep module nesting, such as module inside module inside another module.
- Using too many boolean flags like `create_x` and `create_y` instead of creating separate modules.
- Creating modules that read global Terraform state.
- Wrapping a module only to rename its variables.
- Using `depends_on` on entire modules unnecessarily.
- Copying the same modules separately for each environment.
- Hiding provider configurations inside child modules.

---

## Q22. Terraform vs Crossplane vs Pulumi vs CloudFormation/CDK vs Ansible – How do you choose?

Each tool has a different purpose and use case.

**1. Terraform / OpenTofu**
- Supports a wide range of providers and cloud platforms.
- Provides an explicit plan and apply workflow.
- Has a large user and talent ecosystem.
- It does not continuously reconcile infrastructure. Drift is detected when Terraform runs.

**2. Crossplane**
- Kubernetes-native infrastructure management tool.
- Continuously reconciles the actual infrastructure with the desired state.
- Useful for building platform APIs using Kubernetes and GitOps.
- Requires Kubernetes knowledge and is comparatively heavier.

**3. Pulumi**
- Allows infrastructure to be written using programming languages.
- Supports loops, tests, and packages.
- Provides flexibility, but teams need more discipline to manage that flexibility.

**4. CloudFormation / CDK**
- Provides deep integration with AWS.
- AWS manages the state and rollback process.
- Mainly suitable for AWS environments.

**5. Ansible**
- Mainly used for server configuration and application setup.
- It is not the best choice for managing the complete lifecycle of cloud infrastructure.

**Decision Factors:**

Choose a tool based on:
- Multi-cloud requirements.
- Team skills and experience.
- Available ecosystem and integrations.
- Drift detection and continuous reconciliation requirements.
- Governance and policy requirements.
- Vendor dependency and licensing risks.

---

## Q23. How do you handle multi-cloud or hybrid environments with Terraform without a lowest-common-denominator trap?

Use one common Terraform workflow across all cloud platforms, but keep cloud-specific modules separate.

For example:
- Use the same plan, review, and apply process for every cloud.
- Apply common policies and CI/CD pipelines.
- Create separate modules for AWS, Azure, and GCP to use their native features.
- Create common abstractions only where required.

For example, you can define a common Kubernetes cluster output containing the cluster endpoint and CA certificate.

Do not hide every cloud-specific feature behind one generic module because each cloud has different capabilities.

---

## Q24. Where is the boundary between Terraform and application deployment / configuration management?

Terraform should manage long-lived infrastructure, such as:

- Networks.
- Kubernetes clusters.
- Databases.
- IAM resources.

Application deployments that happen frequently should be handled by deployment tools such as:

- CI/CD pipelines.
- Helm or Argo CD.
- ECS deployment tools.

**Why keep them separate?**

- Application releases may happen many times a day.
- Mixing infrastructure and application deployment in one Terraform state can slow down releases.
- It also increases the blast radius of changes.

Both sides should communicate through a clear interface.

For example:
- Store an application image tag in SSM.
- Let the application deployment stack read infrastructure outputs.

---

## Q25. How do you bootstrap a brand-new environment (the state bucket chicken-and-egg problem)?

The challenge is that Terraform needs a remote state backend, but the backend itself must first be created.

To solve this:

1. Create a small bootstrap Terraform stack.
2. Initially, run this stack using local state.
3. Use it to create the S3 state bucket with versioning and encryption.
4. Apply a policy to prevent accidental deletion of the bucket.
5. Create the lock table, if required.
6. Create the KMS key and pipeline IAM roles.
7. Migrate the local Terraform state into the newly created S3 backend using `terraform init -migrate-state`.

Alternatively, manage the bootstrap resources through a separate minimal process.

Document the complete process in a runbook and keep break-glass admin access outside the regular pipeline.

---

## Q26. How would you measure the maturity and health of your IaC practice?

Measure Terraform platform health using the following metrics:

- **Infrastructure managed by code:** Percentage of resources managed through Terraform.
- **Drift detection:** Number of drift issues and the time taken to fix them.
- **Change failure rate:** Percentage of infrastructure changes that fail.
- **Lead time:** Time required to deliver infrastructure changes.
- **Plan duration:** Time taken to generate Terraform plans.
- **Manual changes:** Number of changes made directly through the cloud console.
- **Policy violations:** Track the trend of security and policy violations.
- **Module adoption:** Check how many teams use approved modules.
- **Version freshness:** Track how frequently teams upgrade module versions.
- **Recovery time:** Measure the time needed to recover from state or pipeline issues.
- **Infrastructure cost:** Track the cost per environment.

These metrics help understand automation adoption, security, reliability, performance, and overall infrastructure management maturity.
