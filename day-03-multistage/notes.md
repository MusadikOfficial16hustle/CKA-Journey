Day 3: Multi-Stage Docker Builds
Goal
Shrink a container image by building the app in one stage and shipping only the finished output in a second, minimal stage. Practised on a React to-do app served by nginx.

App source: piyushsachdeva/todoapp-docker, copied into app/ for demonstration.

The problem multi-stage builds solve
A single-stage image keeps everything used to build the app: compilers, package managers, node_modules, source files. None of that is needed to run a built app, and it only makes the image:

bigger (slower to push, pull and start),

less secure (more software means more attack surface),

harder to maintain.

The idea
One Dockerfile, several FROM stages. Each stage starts from a fresh base image. Files are carried between stages with COPY --from=<stage>. Only the last stage becomes the final image. Earlier stages are discarded after the build.

text
Stage 1 "installer": node + npm + source  -->  npm run build  -->  /app/build
                                                                      |
                                                              COPY --from=installer
                                                                      v
Stage 2 "deployer":  nginx (tiny web server)  +  /usr/share/nginx/html   -->  FINAL IMAGE
Dockerfile structure
text
# Stage 1: build
FROM node:22-alpine AS installer
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: serve
FROM nginx:stable-alpine AS deployer
COPY --from=installer /app/build /usr/share/nginx/html
Check this against the Dockerfile in app/, as it is the source of truth.

Line	Purpose
AS installer	Names the stage so later stages can refer to it.
COPY package*.json ./	Copies only the dependency manifests first, so the npm install layer is cached until dependencies change.
RUN npm install	Installs dependencies (build time only).
COPY . .	Copies the rest of the source after dependencies, to keep cache efficient.
RUN npm run build	Produces static files in /app/build.
FROM nginx:stable-alpine AS deployer	Starts a brand-new, small image for runtime.
COPY --from=installer ...	Pulls only the build output from stage 1.
Syntax reminder: it's --from=installer with an equals sign.

Results
Image	Disk usage	Content size
day02-todo (single-stage, Day 2)	316 MB	82.3 MB
multi-stage (this build)	103 MB	28.9 MB
That's about 3x smaller on disk. The final image holds nginx and static files only, with no Node.js and no node_modules.

What I found inside the final container
The shell opens in /, not /app. cd app fails with "No such file or directory".

/usr/share/nginx/html holds the built site: index.html, static/, manifest.json, favicon.ico and robots.txt.

Each stage starts clean. Anything not explicitly copied from an earlier stage does not exist.

Minimal images ship few tools, so I can't assume bash, vi or curl are there. Use sh, ls and cat.

Commands used
bash
# Get the app
git clone https://github.com/piyushsachdeva/todoapp-docker.git
cd todoapp-docker
touch Dockerfile && vi Dockerfile

# Build and compare
docker build -t multi-stage .
docker images
docker image rm <image>          # remove unused images to free disk space

# Run
docker run -d -p 3000:80 multi-stage
docker ps

# Investigate
docker logs <container>
docker exec -it <container> sh
docker inspect <container>
Flags: -t names the image, -d runs detached, -p host:container maps ports, -it gives an interactive terminal.

Troubleshooting log
1. docker not found in WSL 2
Cause: Docker Desktop's WSL integration wasn't enabled for this distro.

Fix: Docker Desktop > Settings > Resources > WSL Integration, enable my distro, then retry.

2. Port mapping mismatch
Symptom: container was "Up" but localhost:3000 would not load.

Cause: I ran -p 3000:3000, but nginx listens on port 80 inside the container.

Fix: docker run -d -p 3000:80 multi-stage. The format is host:container, and the container side must match the port the app listens on.

3. Slow first build (about 411 s)
Cause: npm install (about 379 s) and pulling the nginx image (about 404 s) over a slow network.

Learning: later builds are much faster thanks to layer caching, as long as package*.json hasn't changed.

Best practices from this lesson
Use multi-stage builds to keep build tools out of the runtime image.

Choose small base images (alpine variants).

Order Dockerfile steps from least to most frequently changing, to maximise cache hits.

Run containers as a non-root user. In Kubernetes this is set with securityContext (runAsNonRoot, runAsUser).

Pin versions (node:22-alpine, not node:latest).

Kubernetes connections (CKA)
Docker concept	Kubernetes equivalent
Small, versioned image	Faster Pod start, quicker image pulls on every node
-p host:container	Service port and targetPort
docker logs	kubectl logs <pod>
docker exec -it c sh	kubectl exec -it <pod> -- sh
docker inspect	kubectl describe pod <pod>
Non-root container	Pod securityContext
Self-check questions
Which stage becomes the final image?

What does COPY --from=installer do, and what happens to the installer stage afterwards?

Why copy package*.json before the rest of the source?

Why did -p 3000:3000 fail here, and what is the correct mapping?

Why is the final image so much smaller?

Try it
bash
docker run -d -p 3000:80 musadikhustle16/multi-stage:1.0
Then open http://localhost:3000. Skip this section if you haven't pushed the image to Docker Hub.
