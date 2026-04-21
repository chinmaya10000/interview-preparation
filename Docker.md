**What is the difference between a Docker image and a Docker container?**

A Docker image is basically a read-only template that contains everything needed to run an application — like the code, runtime, libraries, and dependencies. It’s built using a Dockerfile and can be stored in a registry.



A Docker container is a running instance of that image. When we run an image, Docker creates a container by adding a thin writable layer on top of the image.



Multiple containers can be created from the same image, and each container is isolated with its own writable layer. Also, stopping a container doesn’t delete it — it remains until we explicitly remove it.



**What is the difference between CMD and ENTRYPOINT in a Dockerfile?**

The main difference between CMD and ENTRYPOINT is how they behave when the container starts.



ENTRYPOINT defines the main executable that always runs when the container starts, and it’s not easily overridden.



CMD is used to provide default arguments to the container, or it acts as the default command if no ENTRYPOINT is defined. But if you pass arguments in docker run, CMD gets overridden.



A common pattern is to use ENTRYPOINT for the fixed executable and CMD for default arguments, so you can override behavior at runtime without changing the image.



**What is the difference between COPY and ADD in a Dockerfile?**

The main difference between COPY and ADD is that COPY is simple and predictable, while ADD has some extra features.



COPY is used to copy files from the local build context into the Docker image — it does exactly what it says and nothing more.



ADD, on the other hand, can do everything COPY does, but it also has additional behavior like automatically extracting tar files and downloading content from remote URLs.



Because of these extra features, ADD can sometimes be less transparent, so in most cases it’s recommended to use COPY and only use ADD when you specifically need things like tar extraction.



**What is a multi-stage build and why is it important?**

A multi-stage build in Docker means using multiple FROM statements in a single Dockerfile to separate the build and runtime stages.



In the first stage, we use a full-featured image with build tools to compile or build the application. Then in the final stage, we use a lightweight base image and copy only the required output from the previous stage.



This way, the final image doesn’t include unnecessary build tools or dependencies, making it much smaller, more secure, and efficient.



**What is .dockerignore and why should you always use it?**

.dockerignore is used to exclude files and folders from the Docker build context. When we run docker build, Docker sends everything in the directory to the daemon, and without .dockerignore, that can include unnecessary or sensitive files.



By using .dockerignore, we can prevent things like node\_modules, .git, log files, test data, or environment files from being sent or included in the image.



This helps in two ways — it makes builds faster by reducing the context size, and it improves security by avoiding accidental inclusion of sensitive files.



**Explain Docker networking modes — bridge, host, overlay, and none.**

Docker provides different networking modes depending on how containers need to communicate.



The default is bridge network, where containers run on a private virtual network on the same host. They can talk to each other using container names, and ports are exposed to the host using NAT.



Host network mode means the container shares the host’s network directly. There’s no isolation or port mapping — it gives better performance but less security.



Overlay network is used in multi-host setups like Docker Swarm. It allows containers running on different machines to communicate as if they are on the same network.



And none mode disables networking completely, so the container is fully isolated — useful for batch or secure workloads.



**What is the difference between a Docker volume, bind mount, and tmpfs mount?**

The main difference between a Docker volume, bind mount, and tmpfs mount is how and where the data is stored.



A Docker volume is managed by Docker itself and stored in a dedicated location on the host. It’s the preferred way to persist data because it’s portable, easier to manage, and can be shared across containers.



A bind mount directly maps a specific directory from the host into the container. It gives more control, but it tightly couples the container to the host filesystem, so it’s mainly used in development scenarios like hot reloading.



A tmpfs mount stores data in memory instead of disk. This means the data is temporary and disappears when the container stops, which makes it useful for sensitive or short-lived data like tokens or session information.



**What is Docker Compose and what problems does it solve?**

Docker Compose defines and runs multi-container applications via a single docker-compose.yml file. It solves: starting multiple services with one command, defining inter-service networking and dependencies, managing environment variables per service, and mounting volumes declaratively. Ideal for local development environments that mirror production (app + DB + cache + queue). docker compose up -d starts everything; down tears it all down.



**Explain the difference between ARG and ENV in a Dockerfile.**

The main difference between ARG and ENV is when and where they are available.



ARG is used for build-time variables. It’s only available during the docker build process and does not exist in the running container. We typically pass it using the --build-arg flag, for things like version numbers or build flags.



ENV, on the other hand, is set during build but persists in the final image, so it’s available inside the running container as an environment variable. It’s commonly used for runtime configuration like application settings.



One important thing to note is that we should never use ARG or ENV for sensitive data, because they can be exposed in image history or metadata. Instead, secrets should be injected at runtime using secure methods.



**What are distroless images and why would you use them?**

Distroless images are minimal container images that include only the application and its runtime — they don’t have a shell, package manager, or other OS utilities.



This makes them more secure because the attack surface is very small — there’s no shell to access and fewer components that could have vulnerabilities.



The trade-off is that debugging becomes harder since you can’t exec into the container easily.



In practice, we use distroless images for production workloads to improve security, and keep a separate debug-friendly image with a shell when troubleshooting is needed.



Compared to alternatives like Alpine, distroless images are even more minimal, while Alpine still includes basic tools and a shell.



**How do you handle secrets securely in Docker? What are the anti-patterns?**

Handling secrets securely in Docker is mainly about making sure they’re never baked into the image or exposed in code.



Some common anti-patterns are hardcoding secrets in the Dockerfile, passing them via ENV or ARG, or committing .env files to Git — all of these can expose secrets in image layers, history, or repositories.



Instead, secrets should be injected at runtime. For example, we can use Docker Secrets in Swarm, or fetch secrets from external systems like AWS Secrets Manager or AWS Systems Manager Parameter Store. Another approach is to have the application fetch secrets dynamically at startup using SDKs.



For build-time secrets, we can use Docker BuildKit’s --secret flag, which ensures secrets are not stored in image layers.



In my setup on Kubernetes, we use an external secrets operator to pull secrets from AWS Secrets Manager into the cluster, which keeps everything secure and avoids hardcoding.



**How to attach a EBS volume to docker container?**

To attach an EBS volume to a Docker container, I follow a few steps on the EC2 host.

First, I attach the EBS volume to the EC2 instance using the AWS Console or CLI. If it's a new volume, I format it with mkfs -t ext4, then mount it to a directory like /mnt/ebs-data.

Once mounted, I use the Docker -v flag to mount that path into the container:

docker run -v /mnt/ebs-data:/app/data my-image



**Your Docker image is 1.8GB. The team complains deployments are slow. How do you reduce it?**

Yeah, if the image is that big, first thing I’d do is check what’s actually inside it — usually using docker history or Dive.



Most of the time, the issue is the base image or unnecessary stuff getting bundled in. So I’d switch to something lighter like Alpine or distroless.



Then I’d look at the Dockerfile — if we’re not using multi-stage builds, that’s a big win. We can build in one stage and keep only the final output in the runtime image.



I’d also make sure we’re not including things like dev dependencies, .git, or test files — .dockerignore helps a lot there.



And yeah, cleaning up things like package caches in the same layer also reduces size.



Usually with these changes, the image size drops a lot and deployments become much faster.



**A container works on your local machine but fails in CI with 'permission denied'. What are the likely causes?**

Most common cause: the Dockerfile runs as root locally but CI runs containers as a non-root user (common security hardening). Fix: add a USER instruction in the Dockerfile and ensure file permissions are set correctly before the USER switch. Other causes: mounted volumes with wrong host UID/GID, missing execute permission on an entrypoint script (fix: chmod +x in the Dockerfile or in the repo), or a read-only filesystem in CI that the app tries to write to.



**You need to run the same Docker Compose stack for dev, staging, and prod with different configs. How do you structure it?**

Use Compose override files: docker-compose.yml as the base (shared services), docker-compose.dev.yml for dev overrides (volume mounts for hot reload, debug ports), docker-compose.prod.yml for prod overrides (resource limits, no bind mounts, prod env vars). Run with: docker compose -f docker-compose.yml -f docker-compose.dev.yml up. Keep secrets in .env files excluded from Git — use .env.example as a template.



**A developer accidentally pushed an image with AWS credentials baked into a layer. What do you do?**

Treat this as a security incident: 1. Immediately rotate the exposed AWS credentials — assume they've been compromised. 2. Delete the image from ECR/registry (all tags). 3. Audit CloudTrail for any usage of those credentials. 4. Scan all Dockerfiles and build logs for other credential leaks. 5. Enforce prevention: enable ECR image scanning, add pre-commit hooks (git-secrets, truffleHog), enforce BuildKit secret mounts for any build-time credentials, and add a CI step that scans images with Trivy.



**Your team wants to migrate from a VM-based deployment to Docker containers. What's your approach and what pitfalls do you warn them about?**

I’d take a phased approach. First, containerize the application by writing a Dockerfile and making sure it behaves the same as on the VM.



Then I’d externalize configuration — move things like configs and paths into environment variables. After that, I’d handle state by identifying anything stored on disk and moving it to volumes or external services like a database.



Next, I’d test everything locally using Docker Compose, then push the image to a registry and deploy it to a staging environment before going to production.



Some common pitfalls are applications assuming local persistent storage, hardcoded ports or hostnames, and running multiple processes in a single container. I’d also make sure the app is stateless where possible and follows container best practices.



**You need to build Docker images for both amd64 (CI runner) and arm64 (Apple Silicon dev machines). How?**

Use Docker Buildx with multi-platform builds: docker buildx build --platform linux/amd64,linux/arm64 -t image:tag --push .. Buildx uses QEMU emulation for cross-platform builds on a single machine. In CI (GitHub Actions), use docker/setup-buildx-action + docker/build-push-action with the platform matrix. The result is a multi-arch manifest — Docker automatically pulls the right architecture on each machine.



**A container exits immediately after starting. How do you debug it?**

First, I’d check docker ps -a to see the exited container, then use docker logs to understand why it failed.



If needed, I’d check the exit code using docker inspect — for example, 1 means app error, 137 usually means OOM.



If logs don’t help, I’d override the entrypoint and run a shell to debug inside the container. I’d also verify environment variables and the startup command.



**Docker build is very slow. What are your first optimizations?**

First, I’d check the .dockerignore — a large build context, like including node\_modules, can slow things down a lot.



Then I’d look at the Dockerfile order — making sure dependency installation happens before copying the full source so caching works properly.



I’d also enable BuildKit for better caching and parallel builds, and use cache mounts for package managers if needed.



Finally, I’d check the base image — switching to a smaller image can significantly reduce build time.



**Two containers need to communicate but are on different Docker networks. How do you fix this?**

If two containers are on different Docker networks, they won’t be able to communicate directly.



The fix is to put them on a common network. Either I connect one container to the other’s network using docker network connect, or create a shared network and attach both containers to it.



In Docker Compose, services in the same file are already on the same network, so they can communicate using service names. For separate Compose setups, I’d use an external shared network.



**Your server is running out of disk space. Docker is the culprit. How do you clean up?**

Run docker system df to see what's consuming space (images, containers, volumes, build cache). Clean up: docker image prune -a (remove all unused images), docker container prune (remove stopped containers), docker volume prune (remove unused volumes — careful, data loss!), docker buildx prune (build cache), or nuke everything unused: docker system prune -a --volumes. In CI: add a prune step after builds. In production: set up log rotation and image retention policies in ECR.



**A containerised app can't connect to a database running on the host machine. How do you fix it?**

The issue is usually that localhost inside a container refers to the container itself, not the host machine.



To fix it, I’d use host.docker.internal as the hostname — that works on Docker Desktop. On Linux, I can use the host bridge IP like 172.17.0.1 or map it using --add-host.



A better approach for consistency is to run both the app and database in containers on the same network, so they can communicate using service names.



**You need to run a Docker container as non-root for security but the app writes to /app/logs. How do you handle it?**

If the container runs as a non-root user, I need to make sure the app has write access to /app/logs.



In the Dockerfile, I’d create a user, create the directory, and set proper ownership before switching users — using chown. Then I’d switch to that user with USER.



If a volume is mounted, I’d ensure the host directory has the correct UID/GID or use a named volume so Docker manages permissions.



I’d avoid giving broad permissions like 777 and instead fix ownership properly.



**How do you scan Docker images for vulnerabilities in a CI/CD pipeline?**

In the CI/CD pipeline, I scan Docker images using tools like Trivy right after the image is built and before pushing it to the registry. I configure it to fail the pipeline if critical vulnerabilities are found.



Since we use AWS, I also enable scan-on-push in Amazon ECR, which continuously scans images for new vulnerabilities.



Additionally, we follow a base image update strategy — rebuilding images regularly to pick up security patches even if the application code hasn’t changed.



**You made a change in your application code, rebuilt the Docker image, but the container still shows old behavior. What could be the issue?**

This is usually a caching issue. Docker might be using a cached layer, so the new code isn’t actually included in the image.



I’d rebuild the image with --no-cache to make sure everything is fresh.



It could also be that the container is still running an old image, so I’d verify the image tag and recreate the container.



Another possibility is a volume mount overriding the code inside the container.





























































