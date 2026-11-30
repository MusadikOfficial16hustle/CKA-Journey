Day 2: Dockerizing a Project
Goal
Package a Node.js app into a container image, push it to Docker Hub, then pull it and run it as a container.

Big picture
text
Dockerfile --build--> Image --tag--> Image (named for registry) --push--> Docker Hub
                                                                              |
                                          Container <--run-- Image <--pull----+
Dockerfile: a text recipe that describes how to build an image.

Image: a read-only package containing the app, its dependencies and a minimal OS.

Container: a running instance of an image.

Registry: a server that stores and distributes images (Docker Hub).

Repository: one app's collection of image versions inside a registry.

Why containers matter
The same image runs identically on a laptop, in Test and in Prod.

This removes the "works on my machine" problem.

Kubernetes runs containers, so every Pod I write later is built on this workflow.

Dockerfile used
text
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
Instruction	Meaning	When it runs
FROM	Base image to start from (Alpine = very small Linux)	Build
WORKDIR	Sets the working directory, like cd	Build
COPY . .	Copies local files (first .) into the container directory (second .)	Build
RUN	Executes a command and saves the result as a layer	Build
CMD	Default command when the container starts	Run
EXPOSE	Documents the port the app listens on	Metadata
Key distinction: RUN happens when building the image. CMD happens when starting the container.

Layers
Each instruction creates a layer.

Layers are cached, so unchanged layers are not rebuilt.

Layers are pushed and pulled individually, and layers a registry already has are skipped ("Mounted from ...").

Image size: about 217 MB locally, about 81 MB on Docker Hub, because pushes are compressed.

Image naming and tags
text
<registry>/<username>/<repository>:<tag>
docker.io/musadikhustle16/test-repo:latest
A tag is a version label. If none is given, Docker uses latest.

docker tag does not copy the image. It adds a second name pointing to the same image.

The registry name format is what Kubernetes uses in image: fields.

latest is a poor choice in production, because you can't tell which version is running. Use explicit versions like 1.0.

Commands
bash
docker build -t day02-todo .
docker images
docker login -u <username>
docker tag day02-todo <username>/test-repo:latest
docker push <username>/test-repo:latest
docker pull <username>/test-repo:latest
docker run -d -p 3000:3000 <username>/test-repo:latest
docker ps
docker logs <container>
docker logs -f <container>
docker exec -it <container> sh
docker <command> --help
-t names (tags) the image at build time.

-d runs detached, in the background.

-p 3000:3000 maps host port to container port (host first).

-it gives an interactive terminal.

Alpine has no bash, so use sh.

Without --name, Docker assigns a random name (mine was fervent_saha).

Docker Hub notes
Public repositories can be pulled by anyone. Private ones are limited to me and collaborators.

Pushing to a repo that doesn't exist creates it automatically, but creating it first lets me set visibility and a description.

docker login is required before pushing, otherwise: access denied.

Official images (such as node) carry a badge and are the safest base images.

Troubleshooting log
1. Push failed: timeout awaiting response headers
Cause: network stalled while uploading a layer to registry-1.docker.io. Login, tag and repo name were all correct.

Fix: run the same docker push again. Finished layers are skipped, so it resumes. If it keeps failing, check VPN, DNS or MTU (common on WSL2), or switch networks.

2. docker exec requires at least 2 arguments
Cause: I gave the container name but no command to run.

Fix: docker exec -it <container> sh

3. No such container: fervant_saha
Cause: typo in the container name. The real name was fervent_saha.

Fix: copy the exact name from docker ps, or use the container ID.

4. Reading logs
docker logs <container> showed Listening on port 3000, which confirmed the app started correctly.

Docker to Kubernetes mapping
Docker	Kubernetes
Docker	Kubernetes
Image name user/repo:tag	image: field in the Pod spec
docker run	Pod / Deployment
-p host:container	Service / containerPort
docker logs	kubectl logs <pod>
docker exec -it c sh	kubectl exec -it <pod> -- sh
Dockerfile CMD / ENTRYPOINT	Pod args / command
docker ps	kubectl get pods
Things to improve next
The image is larger than it needs to be. Look into .dockerignore, so node_modules isn't copied in, and multi-stage builds.

Use version tags instead of latest.

Learn how containers use Linux namespaces and cgroups for isolation.

Link image - https://hub.docker.com/r/musadikhustle16/test-repo

Try it:

docker pull musadikhustle16/test-repo:latest and docker run -d -p 3000:3000 musadikhustle16/test-repo:latest

Self-check questions
What is the difference between an image and a container?

What is the difference between RUN and CMD?

Why must an image be tagged with my username before pushing?

What does -p 3000:3000 mean, and which side is the host?

Why can a failed push be resumed without re-uploading everything?
