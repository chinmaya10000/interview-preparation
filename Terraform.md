**What is the difference between terraform plan and terraform apply?**
Terraform plan is dry run it show what terraform will create, modify or destroy without making any actual changes. Terraform apply executes those changes against real infrastructure. I always run plan before apply in production, and save the plan file with -out=tfplan so apply runs exactly what was reviewed.



**Explain the purpose of the terraform state file. Where should it be stored in production?**
The Terraform state file is used to store the current state of the infrastructure that Terraform manages. It keeps a mapping between the resources defined in the configuration files and the actual resources created in the cloud.



Terraform uses this state file to determine what changes need to be made during operations like plan and apply, so it can perform incremental updates instead of recreating everything.

In production, the state file should never be stored locally. It should be stored in a remote backend like Amazon S3, along with a locking mechanism such as DynamoDB to prevent concurrent modifications.



**What is a terraform module and when would you use one?**

Terraform modules are self-contained packages of Terraform configuration that can be reused across different projects or components.

We use them to avoid repetition, enforce consistency, and organize infrastructure into logical components.


**What is the difference between count and for\_each in Terraform?**

Both count and for\_each are used to create multiple instances of a resource in Terraform, but they differ in how they identify and manage those resources.

count works with a numeric index and creates resources based on a number, while for\_each works with a map or set of strings and creates resources based on unique keys.



**What are terraform workspaces and what are their limitations?**
Workspaces let you manage multiple state files from the same config — useful for lightweight environment separation (dev/stage/prod). Limitations: all workspaces share the same backend config and code, making them hard to differentiate substantially. For real environment separation, separate directories or separate root modules per environment is more maintainable and safer.



**How does terraform import work and what are its gotchas?**

Terraform import is used to bring an existing infrastructure resource into Terraform state without creating or modifying it. It allows Terraform to start managing resources that were created outside of Terraform.

The key point is that terraform import only updates the state file — it does not generate the corresponding HCL configuration. So we must manually write the resource block in code to match the existing resource.

One major gotcha is that if the configuration doesn’t exactly match the actual resource, Terraform will detect drift during terraform plan and may try to modify or even recreate the resource.



**Explain terraform lifecycle blocks — specifically prevent\_destroy, create\_before\_destroy, and ignore\_changes.
prevent\_destroy** blocks accidental deletion of critical resources (e.g., RDS, S3).

**create\_before\_destroy** creates the replacement before destroying the old — important for zero-downtime replacements. 

**ignore\_changes** tells Terraform to ignore drift on specific attributes (e.g., auto-scaled ASG desired count that gets modified outside Terraform).



**What is the difference between local-exec and remote-exec provisioners, and should you use them?**

local-exec runs commands on the machine where Terraform is executed, such as your local system or CI/CD runner. With local-exec, I might update a DNS record or trigger another system locally.

remote-exec connects to the provisioned resource, typically via SSH or WinRM, and runs commands directly on that resource after it is created. With remote-exec, I might SSH into the EC2 instance and install packages or run setup scripts.

A null\_resource is a resource that doesn’t create infrastructure but is used to run provisioners or trigger actions based on changes. It’s often combined with local-exec or remote-exec using triggers to re-run actions when inputs change.



**How do you manage secrets in Terraform without hardcoding them?**

Secrets should never be hardcoded in Terraform configuration files or committed to version control. Instead, they should be managed securely using external systems and injected at runtime. Common approaches include passing sensitive values through environment variables like TF\_VAR\_\*, or retrieving them from services such as AWS Systems Manager Parameter Store and AWS Secrets Manager using Terraform data sources. In CI/CD pipelines like GitHub Actions, secrets can be securely stored and injected during execution, often combined with OIDC-based authentication to access AWS without static credentials.



**What is terraform taint and when would you use it? (and what replaced it?)**
Terraform taint was used to manually mark a resource as “tainted,” meaning Terraform would destroy and recreate it on the next apply. It was useful when a resource was in a bad or inconsistent state. Replaced by the **terraform apply -replace=resource\_name**



**What is Drift?**

Drift in Terraform basically means your real infrastructure doesn’t match what’s defined in your Terraform code anymore. This usually happens when someone makes manual changes outside Terraform — like modifying an EC2 instance directly in the AWS console or changing a security group rule. Terraform detects this when you run terraform plan, and it shows differences between the actual state and your configuration.



**Your terraform apply fails halfway through. Some resources were created, some weren't. How do you recover?**

If a Terraform apply fails midway, I don’t panic — first I run terraform plan to understand what actually got created and what’s pending, since the state file already tracks successful resources.

Then I fix the root cause of the failure, like missing IAM permissions, quota limits, or configuration issues. After that, I simply re-run terraform apply. Terraform is idempotent, so it will only create the missing resources and won’t touch what’s already created.



If I notice any inconsistency in the state, I use commands like terraform state list to inspect and terraform state rm or import if cleanup is needed.





**A teammate deleted an S3 bucket manually. Terraform now wants to recreate it but there's important data inside. What do you do?**
First, I wouldn’t run terraform apply immediately because that could recreate the bucket and risk losing or overwriting data.

I’d first verify the actual state in AWS. If the bucket still exists but was removed from Terraform state, I’d use terraform import to bring it back under Terraform management.

If the bucket was actually deleted, I’d focus on data recovery first — for example, restoring from S3 versioning or backups — before letting Terraform recreate anything.

Once the data is safe and the resource is back in a stable state, I’d sync Terraform again using import or apply.

To prevent this in future, I’d add a lifecycle { prevent\_destroy = true } rule and enforce that all changes go through Terraform instead of manual actions.



**You need to manage 3 environments (dev/stage/prod) with mostly the same infra but some differences (instance sizes, replica counts). How do you structure this?**

I usually handle this using a module-based structure. I create reusable modules for common infrastructure components, like VPC, EKS, or EC2, inside a modules/ directory.



Then I maintain separate environment folders like environments/dev, stage, and prod. Each environment acts as a root module and calls the same shared modules, but with different variable values — for example, smaller instance types and fewer replicas in dev, and larger, highly available setups in prod.



I also keep separate remote state configurations for each environment, typically using different S3 prefixes or even separate buckets, along with state locking using DynamoDB.



**Your CI/CD pipeline runs terraform apply on every merge to main. A bad PR gets merged. How do you limit blast radius?**
I wouldn’t allow direct auto-apply on every merge to main, especially for production. Instead, I’d enforce a plan → approval → apply workflow.



In my setup, Terraform runs plan automatically, but apply for sensitive environments like prod requires manual approval. In GitHub Actions, I use environment protection rules with required reviewers, so production changes can’t go through without validation.



I also use branch protection to prevent unreviewed or risky PRs from being merged in the first place.



Additionally, I keep separate state backends per environment, so even if something goes wrong, the impact is isolated and doesn’t affect all environments.



In case a bad change still goes through, I rely on Terraform state versioning in S3 for rollback, and in critical cases, I can use targeted applies to limit further impact while fixing the issue.



**You need to migrate an existing Terraform state from a local backend to an S3 remote backend with no downtime. How?**

To migrate Terraform state from local to an S3 backend without downtime, I first configure the S3 backend inside the terraform block with the required bucket, key, region, and DynamoDB table for state locking.



Before making any changes, I ensure no one else is running Terraform to avoid conflicts. Then I run terraform init -migrate-state, which automatically moves the existing local state to the S3 backend after confirmation.



This process doesn’t recreate or modify any infrastructure — it only migrates the state safely.



After migration, I verify everything by running terraform plan to ensure there are no unexpected changes. Finally, I remove the local state file and make sure the team uses the remote backend going forward.





**A developer accidentally ran terraform destroy on a staging environment. Walk me through the recovery.**

First, I’d confirm what exactly was destroyed and assess the impact — whether it’s only infrastructure or if data resources like RDS or S3 were affected.



Then I’d check the Terraform state in S3. If versioning is enabled, I’d restore the last known good state file to understand the previous infrastructure setup.



After that, I’d run terraform plan and apply to recreate the infrastructure. Since Terraform is declarative, it will rebuild resources as defined in the code.



For data recovery, I’d rely on backups — for example, restoring RDS from snapshots or recovering S3 data if versioning was enabled. Infrastructure can be recreated, but data needs separate recovery steps.



Once everything is restored, I’d focus on prevention — like adding prevent\_destroy to critical resources, restricting destroy permissions via IAM, and enforcing approval workflows in CI/CD so such actions can’t happen accidentally.



**You run terraform plan and see 47 resources being recreated due to a single variable change. How do you investigate and minimize impact?**

If I see a large number of resources being recreated from a small change, I pause and investigate before applying anything.



First, I review the terraform plan carefully to identify which attribute change is causing the cascade — it’s often something like a name, identifier, or index-based reference that forces recreation.



Then I trace where that variable is used in the code to understand why it’s impacting so many resources. For example, if it’s used in resource names or part of a count index, it can trigger widespread changes.



To minimize impact, I check if the change is actually required. If it’s cosmetic, I may use lifecycle { ignore\_changes = \[...] } to avoid unnecessary updates. If the issue is structural, I refactor the code — for example, switching from count to for\_each for better stability, or using stable identifiers instead of dynamic names.



In critical environments, I would apply changes in a controlled way — validating in a lower environment first and avoiding full-scale changes until I’m confident. I only use -target cautiously for temporary isolation, not as a long-term solution.



**Two engineers apply Terraform simultaneously. One gets a state lock error. What's happening and how do you resolve it?**

This happens because Terraform uses state locking to prevent concurrent changes. When one engineer runs terraform apply, it locks the state — usually using DynamoDB in an S3 backend — so no one else can modify it at the same time.



The second engineer gets a state lock error because Terraform is protecting the state from being corrupted by parallel updates.



In normal cases, the fix is simple — just wait for the first apply to complete and release the lock.



If the first apply crashed and left a stale lock behind, then I would use terraform force-unlock with the lock ID to manually remove it. But I’d only do that after confirming no other apply is actually running, to avoid corrupting the state.





**Your terraform plan shows a change you didn't make — 'drift'. How do you handle it?**

If I see drift in a Terraform plan, it means something in the infrastructure was changed outside of Terraform.



First, I run terraform plan or a refresh-only plan to clearly see what has changed. Then I verify the change — whether it was intentional or unauthorized.



If the change was valid and needs to be kept, I update the Terraform code to match the current state so everything stays consistent.



If the change was not intended, I apply Terraform to bring the infrastructure back to the desired state defined in code.



Long term, I try to prevent drift by restricting direct changes using IAM policies and enforcing that all infrastructure updates go through Terraform.



**You need to rename a Terraform resource (e.g., aws\_s3\_bucket.old to aws\_s3\_bucket.new) without destroying and recreating it.**

To rename a Terraform resource without recreating it, I use terraform state mv. This updates the resource name in the state file without touching the actual infrastructure.



First, I update the resource name in my Terraform code — for example, from aws\_s3\_bucket.old to aws\_s3\_bucket.new. Then I run terraform state mv aws\_s3\_bucket.old aws\_s3\_bucket.new to reflect that change in the state.



After that, I run terraform plan to make sure there are no changes, which confirms that the resource is only renamed in state and not recreated.



**Tell me about a time you broke production with a Terraform change. What happened and what did you learn?**

In one case, I made a Terraform change to update a variable that was used in resource naming. I didn’t fully realize that this attribute was immutable, so during terraform plan it showed multiple resources would be recreated. I underestimated the impact and applied it in a staging environment that was actively being used.



As a result, several resources were recreated, which caused temporary downtime for that environment.



As soon as I noticed the issue, I stopped further changes, reviewed the plan output carefully, and restored the environment by reapplying the previous stable configuration. Since everything was defined in code, recovery was straightforward, though it took some time to stabilize.



After this incident, I made a few important changes — I became much more careful in reviewing plans, especially for destructive changes, and started validating changes in lower environments first. I also added safeguards like approval gates in our CI/CD pipeline using GitHub Actions, and used lifecycle rules like prevent\_destroy for critical resources.



It helped me understand how small changes in Terraform can have a large impact, and the importance of controlled deployments.



**How do you ensure your team follows Terraform best practices consistently?**

To ensure Terraform best practices are followed consistently, I focus on standardizing both process and tooling across the team.



First, all Terraform changes go through code review — no direct commits to main. This helps catch issues early and ensures consistency in how we write infrastructure.



I also enforce pre-commit checks using tools like terraform fmt, validate, along with linters and security scanners, so basic quality and security checks happen automatically. The same checks are also part of our CI pipeline, so they’re not optional.



From a design perspective, we use a shared module library for common infrastructure patterns, which avoids duplication and enforces best practices by default.



We also standardize remote state usage and naming conventions, and document everything in a team runbook so everyone follows the same approach.



In my role, I’ve helped centralize the IaC workflow — ensuring all changes go through a controlled pipeline with proper validation, which keeps our Terraform usage consistent and reliable.

**A product manager is asking why it takes 2 days to provision a new environment. How do you explain and what do you propose?**

Right now, the reason it takes around 2 days is because a lot of the infrastructure setup is still manual — things like creating resources, configuring networking, and setting up services step by step. This not only takes time but also introduces the risk of inconsistencies or errors.



To improve this, I’d propose automating the entire environment provisioning using Terraform modules. We can standardize the infrastructure and make it reusable, so creating a new environment becomes a one-click or pipeline-driven process.



By integrating this with our CI/CD pipeline, we can provision a complete environment in around 20–30 minutes instead of days.



There would be an initial effort to build and test these modules — maybe a couple of weeks depending on complexity — but after that, it significantly reduces setup time, improves consistency, and allows teams to spin up environments on demand.



**How to utilize terraform in your previous projects?**

In my previous project, we used Terraform extensively to provision and manage AWS infrastructure for a microservices-based application. We had around 15 services, and infrastructure requests like S3, ECS, RDS, or EC2 were typically raised through Jira.



My role was to use our existing Terraform modules to provision these resources. We followed a modular approach with reusable modules for networking, IAM, compute, and storage, so I didn’t have to write code from scratch — just pass the required variables. This helped maintain consistency across dev, staging, and production environments.



For state management, we used an S3 backend with DynamoDB locking, which allowed multiple engineers to work safely without conflicts. I also integrated Terraform into our CI/CD pipeline using Jenkins, where plan and apply were automated with approval gates.



Overall, Terraform helped us move from manual provisioning to automated, consistent infrastructure, significantly reducing setup time and minimizing errors.















































