**Self Intro:**

Hi, good morning. I’m Chinmaya, a DevOps Engineer with around 3 years of experience specializing in cloud infrastructure, CI/CD automation, and Kubernetes-based systems.



I started my career at Insta Global Source, where I worked on building deployment pipelines and managing containerized applications on AWS. Currently, I’m working at Treez Enterprise, handling end-to-end DevOps responsibilities across the infrastructure lifecycle.



My core stack includes AWS, Kubernetes, Docker, Terraform, ArgoCD, and GitHub Actions. I’ve designed and provisioned infrastructure using Terraform, including VPCs, EKS clusters, IAM with OIDC, and secure backend configurations.



On the CI/CD side, I’ve built GitOps-based pipelines where code changes flow from GitHub to EKS via ArgoCD, with integrated security scanning and automated deployments across microservices.



I’ve also implemented monitoring and logging using Prometheus, Grafana, and the ELK stack to ensure system reliability and observability.

**About Project:**
I worked on building a GitOps-based CI/CD pipeline for a microservices application running on AWS EKS.



On the infrastructure side, I used Terraform to provision the complete setup, including VPC, EKS cluster, ECR repositories, and IAM roles with OIDC for secure GitHub Actions authentication. I also deployed ArgoCD and the AWS Load Balancer Controller using Helm, ensuring everything was fully version-controlled and reproducible.



For CI/CD, I implemented a GitHub Actions workflow that detects which microservice is changed in a commit and builds only that service, which helped optimize build time. The Docker image is pushed to ECR, and the pipeline updates the image tag in a separate GitOps repository using Kustomize. ArgoCD then automatically syncs the changes to the cluster.



This approach eliminated manual deployments, improved release consistency, and reduced deployment time significantly.

**Tell me about a challenge you faced:**

One challenge I faced was handling Git conflicts in our GitOps repository when multiple microservices were being built and deployed in parallel.



The issue was that during the CI pipeline, the Kustomize image update step was running concurrently for different services, which caused overlapping commits and conflicts in the GitOps repo.



I analyzed the pipeline flow and identified that the problem was due to parallel updates to the same branch. To fix this, I restructured the pipeline so that the image update step runs sequentially after all builds are completed, ensuring only one commit happens at a time.



After this change, we eliminated Git conflicts, improved deployment stability, and made the GitOps workflow more reliable.

**Tell me about a time you improved something proactively:**

I noticed that our GitHub Actions IAM role had broader permissions than required, which posed a potential security risk.



I proactively reviewed the permissions, identified the exact access needed for ECR operations, and updated the IAM policy to follow the principle of least privilege.



After implementing this, we reduced unnecessary access and improved the overall security posture of the pipeline.



**Tell me about a time you worked under pressure.:**

One situation where I worked under pressure was when our EKS nodes were not scaling down properly, which was increasing AWS costs. Since it was impacting production costs, I had to investigate and fix it carefully without disrupting running workloads.



I checked the Cluster Autoscaler logs and identified that some configuration flags were misconfigured, which was preventing nodes from terminating. I updated the Helm values with the correct settings and closely monitored the cluster to ensure nodes started scaling down safely.



After the fix, the cluster began scaling as expected, reducing unnecessary resource usage and optimizing costs.

**Can you walk me through your GitOps pipeline in detail?**



The pipeline starts when a developer pushes code to GitHub.



GitHub Actions gets triggered and first performs CI steps like dependency installation, unit testing, and security scans such as SonarQube and Trivy.



We use path-based filtering to detect which microservice has changed, so only that service is built, which improves efficiency. The Docker image is then built and pushed to Amazon ECR using OIDC-based authentication, so we don’t use static AWS credentials.



After pushing the image, the pipeline updates the image tag in a separate GitOps repository using Kustomize. This repository contains all Kubernetes manifests and acts as the single source of truth for deployments.



ArgoCD continuously monitors this GitOps repository, and when it detects changes, it automatically syncs them to the EKS cluster and deploys the updated service.



In case of failures, we can easily roll back by reverting the Git commit, and ArgoCD will restore the previous state.



This setup helped us automate deployments, improve consistency, and reduce manual intervention significantly.









































