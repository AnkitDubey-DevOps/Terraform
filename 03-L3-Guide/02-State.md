
# Terraform Interview Questions – L3 (Architecture & Best Practices)

## Q10. How do you decide how to split Terraform state?

**Answer:**

Splitting Terraform state is one of the most important architecture decisions.

We should split state based on:

- **Blast Radius:** How much infrastructure can be affected if an apply fails?
- **Rate of Change:** How frequently does the infrastructure change?
- **Ownership:** Which team manages the infrastructure?
- **Permissions:** Who should have access to manage the resources?

A simple rule is that resources with different owners, change frequencies, or access requirements should generally have separate state files.

### What happens if we have too few or too many states?

**Too few states:**
- Terraform plans become slower.
- A failure can affect more infrastructure.
- Multiple teams may face state-locking conflicts.

**Too many states:**
- Managing dependencies becomes difficult.
- More effort is required to coordinate execution order.
- Cross-state communication becomes complex.

### Typical state separation

We can split infrastructure based on:

- AWS account.
- Region.
- Infrastructure layer, such as Network, Security, Data, Platform, and Application.
- Individual application services.

### Questions to consider when splitting state

| Question | When should we split? |
|---|---|
| Do different teams own the resources? | Yes, separate state and permissions. |
| Do resources change at different rates? | Yes, separate frequently changing resources from stable ones. |
| Would a failed apply affect unrelated infrastructure? | Yes, reduce the blast radius. |
| Does a Terraform plan take several minutes? | Consider creating smaller states. |
| Are environments or accounts different? | Keep their states separate. |

**Best practice:** Design state boundaries around ownership, security, change frequency, and blast radius.

---

## Q11. How do Terraform stacks depend on each other at scale? What are the trade-offs?

**Answer:**

When infrastructure is divided into multiple Terraform states or stacks, we need a way to share information between them.

There are different approaches.

### 1. terraform_remote_state

It allows one Terraform configuration to read outputs from another Terraform state.

**Advantages:**
- Simple to configure.
- Easy to share resource outputs between stacks.

**Disadvantages:**
- The reader generally needs access to the entire state file, which may contain sensitive information.
- It creates tighter coupling between stacks.

### 2. Data Sources Using Tags or Names

We can use cloud provider data sources to find resources using their names or tags.

**Advantages:**
- Loose coupling between stacks.
- No need to provide access to another Terraform state file.

**Disadvantages:**
- Requires proper tagging and naming standards.
- Resource lookups can be slow.

### 3. SSM Parameter Store / Secrets Manager

We can publish important resource outputs to AWS SSM Parameter Store or Secrets Manager.

Other Terraform stacks or tools can read these values.

This creates a shared contract between teams.

### 4. Orchestration Tools

We can use orchestration tools to manage dependencies and execution order between stacks.

Examples:

- Terragrunt dependency blocks.
- HCP Terraform run triggers.
- HCP Terraform Stacks.
- Spacelift.
- env0.
- Scalr.

HCP Terraform Stacks can help manage multiple components and deployments together. Their availability and limits should be checked for the required environment.

**Best practice:** Treat outputs shared between teams as a versioned API. Avoid renaming or removing outputs without coordinating with their consumers.

---

## Q12. How do you recover from state corruption, divergence, or an accidental state push?

**Answer:**

If Terraform state becomes corrupted or incorrect, we should recover it carefully to avoid damaging the infrastructure.

### Recovery steps:

**Step 1: Stop all Terraform operations**

Stop running pipelines and manual Terraform commands to prevent further state changes.

Make sure the state is not being modified by another process.

**Step 2: Find the last good state version**

Recover the previous valid state from:

- S3 bucket versioning.
- HCP Terraform state history.
- Available state backups.

Compare the backup with the current state.

**Step 3: Restore the correct state**

Use `terraform state push` to upload the recovered state file.

```bash
terraform state push backup.tfstate
```

Terraform checks the state serial and lineage.

Use `-force` only when you fully understand the consequences.

**Step 4: Check the infrastructure**

Run:

```bash
terraform plan
```

You can also use:

```bash
terraform plan -refresh-only
```

This helps identify differences between the state file and actual infrastructure.

**Step 5: Import missing resources**

If resources were created after the backup was taken, import them into Terraform state.

**Step 6: Perform a post-mortem**

Identify:
- Why was an incorrect state pushed?
- Who had permission to modify the state?
- Were backups and versioning properly configured?
- How can we prevent the same issue in the future?

**Best practice:** Always maintain state versioning, backups, locking, and restricted access.

---

## Q13. How do you refactor Terraform modules without recreating infrastructure?

**Answer:**

We can use `moved` blocks to change resource addresses without destroying and recreating the actual infrastructure.

They are useful when:

- Renaming a resource.
- Moving a resource into or out of a module.
- Changing from `count` to `for_each`.

Terraform understands that the resource has only changed its address, not its actual identity.

### Example 1: Moving a resource into a module

```hcl
moved {
  from = aws_s3_bucket.logs
  to   = module.storage.aws_s3_bucket.logs
}
```

Here, the resource is moved from the root module into the `storage` module.

### Example 2: Changing count to for_each

```hcl
moved {
  from = aws_subnet.private[0]
  to   = aws_subnet.private["a"]
}
```

Here, Terraform understands that the existing subnet is now identified using the key `"a"` instead of index `0`.

### Important points:

- Add a `moved` block for every address change.
- Include moved blocks in the module so consumers can upgrade without manually running state commands.
- Multiple moves can be chained across module versions.
- Moved blocks cannot move resources between separate state files.

For moving resources between different state files, we can use `terraform state mv -state-out` or an import-and-removed-block approach.

**Best practice:** Use `moved` blocks for normal refactoring because they are part of the Terraform code and can be reviewed through pull requests.

---

## Q14. What is your strategy for importing a large infrastructure estate containing thousands of resources?

**Answer:**

When importing thousands of existing cloud resources into Terraform, I would follow an automated and step-by-step approach.

### Step 1: Discover existing resources

First, identify the existing infrastructure using tools such as:

- AWS Config.
- AWS Resource Explorer.
- Resource tags.

### Step 2: Generate import blocks

Create Terraform import blocks using scripts.

Import blocks also support `for_each`, which helps when importing multiple resources.

### Step 3: Generate Terraform configuration

Use:

```bash
terraform plan -generate-config-out=generated.tf
```

This can generate initial Terraform configuration for resources being imported.

### Step 4: Clean and modularize

Review the generated configuration, remove unnecessary details, and organize resources into reusable modules.

### Step 5: Import in batches

Import resources in smaller batches based on:

- AWS services.
- Accounts.
- Infrastructure layers.

### Step 6: Verify the migration

Run Terraform plan and make sure it shows:

```text
No changes.
```

### Additional precautions:

- Keep the existing infrastructure management tool responsible for the resources until the import is verified.
- Freeze manual console changes during the migration window.
- Avoid importing everything at once.

**Best practice:** Automate discovery and imports, work in small batches, and verify each batch before moving to the next.

---

## Q15. Which Terraform backends are available, and what do you consider when choosing one?

**Answer:**

Terraform backends define where the state file is stored and how Terraform operations access it.

Some commonly used backends are:

| Backend | Storage Platform |
|---|---|
| `s3` | AWS S3 |
| `azurerm` | Azure Blob Storage |
| `gcs` | Google Cloud Storage |
| `remote` | HCP Terraform |
| `http` | HTTP endpoint |
| `pg` | PostgreSQL |
| `consul` | HashiCorp Consul |
| `kubernetes` | Kubernetes Secrets |

### Factors to consider when choosing a backend:

1. **State Locking:** Does it support locking to prevent concurrent state modifications?
2. **Encryption:** Is the state file encrypted?
3. **Versioning:** Can we recover previous state versions?
4. **Access Control:** Can we restrict access to authorized users and teams?
5. **Availability and Disaster Recovery:** Can we recover state if the backend becomes unavailable?
6. **Audit Logging:** Can we track who accessed or modified the state?
7. **Performance:** Can it handle large state files efficiently?
8. **Management:** Who is responsible for maintaining the backend?

### Another important consideration

The backend also determines whether Terraform operations run locally or remotely.

For example, HCP Terraform supports remote execution, while an S3 backend is commonly used with local or CI/CD-based Terraform execution.

**Best practice:** Choose a backend based on security, locking, availability, performance, and operational requirements.

---

## Q16. How do you keep a large Terraform infrastructure environment fast?

**Answer:**

When managing large infrastructure, Terraform plans and applies can become slow.

We can improve performance using the following approaches.

### 1. Split Large State Files

This is one of the biggest performance improvements.

Smaller state files contain fewer resources, which reduces the amount of work required during planning.

### 2. Reduce Unnecessary Data Sources

Data sources make API calls to cloud providers.

Avoid unnecessary data source lookups, especially when they call slow APIs repeatedly.

### 3. Use Refresh Carefully

We can use:

```bash
terraform plan -refresh=false
```

This skips refreshing existing resources.

However, use it only in controlled situations, such as a second plan immediately after a successful refresh.

### 4. Tune Parallelism

We can increase parallelism when the cloud API allows more concurrent requests.

If we receive throttling errors, reduce parallelism.

Example:

```bash
terraform apply -parallelism=5
```

### 5. Use Provider Caching

We can share a provider plugin cache using:

```text
TF_PLUGIN_CACHE_DIR
```

We can also use pre-built CI/CD images that already contain the required providers.

### 6. Run Plans Only for Changed Directories

Use CI/CD path filters or affected-stack detection to execute Terraform only for the directories that have changed.

### 7. Avoid Expensive for_each Lookups

Avoid large `for_each` maps that perform expensive data source lookups for every item.

### 8. Avoid Using -target for Performance

Do not use `-target` as a regular performance optimization.

It skips normal dependency processing for parts of the configuration and can leave infrastructure in an unexpected or partially updated state.

**Best practice:** Use smaller states, efficient data lookups, provider caching, and optimized CI/CD pipelines.

---

## Q17. How do you perform a safe and progressive rollout of infrastructure changes?

**Answer:**

We should treat infrastructure changes like application releases.

Instead of deploying changes to every environment at once, we should roll them out gradually.

### 1. Follow Environment-Based Deployment

Deploy changes in stages:

```text
Development → Staging → Production
```

Test the changes in lower environments before moving to production.

### 2. Use Canary Accounts or Regions

Deploy changes to a small number of accounts or regions first.

If everything works correctly, continue with the remaining environments.

### 3. Automate Plan Reviews

Review Terraform plans before applying changes.

Require approval for risky operations, especially:

- Resource destruction.
- Resource replacement.
- Changes to critical infrastructure.

### 4. Use Change Windows

Schedule risky infrastructure changes during approved maintenance windows.

### 5. Use Feature Flags

Use Terraform variables to control whether a feature or infrastructure component is enabled.

### 6. Follow the Expand-Contract Approach

Instead of removing old infrastructure immediately:

1. Add the new infrastructure.
2. Migrate traffic or dependencies to the new infrastructure.
3. Verify that everything works.
4. Remove the old infrastructure.

### 7. Monitor and Prepare Rollback

Monitor infrastructure after deployment.

Agree on a rollback strategy before making changes.

Possible approaches include:

- Revert the Git commit and apply the previous configuration.
- Restore a state backup when appropriate for state recovery.

**Important:** Restoring an old state file alone does not roll back actual cloud infrastructure. Infrastructure changes must be handled separately.

**Best practice:** Use gradual deployments, automated approvals, monitoring, and a clear rollback plan.

---

## Q18. How do you manage secrets and credentials end to end in a Terraform platform?

**Answer:**

Managing secrets securely is important in Terraform because credentials and passwords can expose critical infrastructure.

We should protect secrets throughout authentication, resource creation, storage, and deployment.

### 1. Identity and Authentication

Avoid using long-lived static access keys.

Instead, use:

- OIDC (OpenID Connect).
- Workload identity.
- Short-lived authentication tokens.
- Vault dynamic credentials.
- HCP Terraform dynamic credentials.

For example, a CI/CD pipeline can use OIDC to assume an AWS IAM role without storing permanent AWS access keys.

### 2. Managing Secrets in Resources

Whenever possible, let services generate and rotate their own credentials.

For example, Amazon RDS supports managed master passwords through AWS Secrets Manager.

For other secrets, read them from a secrets management service when required.

Use Terraform ephemeral resources and write-only arguments where supported to prevent secret values from being stored in state.

### 3. Securing State and Plan Files

Terraform state files and saved plan files may contain sensitive information.

We should:

- Encrypt state and plan artifacts.
- Restrict access using IAM permissions.
- Avoid exposing sensitive values in logs.
- Never commit state files or secret files to Git.

### 4. Secret Scanning and Rotation

Use secret-scanning tools in pull requests and CI/CD pipelines.

If a secret is exposed, revoke or rotate it immediately.

**Best practice:** Use short-lived credentials, centralized secret management, encrypted storage, restricted access, and automatic secret rotation wherever possible.
