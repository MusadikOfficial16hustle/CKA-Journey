# Day 4: kind Setup and Installation (WSL2)

> Covers installing Docker, kubectl, and kind on WSL2, plus WSL2-specific notes.

## Table of contents
1. [WSL2 overview](#1-wsl2-overview)
2. [Install Docker](#2-install-docker)
3. [Install kubectl](#3-install-kubectl)
4. [Install kind](#4-install-kind)
5. [Verify installation](#5-verify-installation)
6. [WSL2-specific notes](#6-wsl2-specific-notes)
7. [Troubleshooting](#7-troubleshooting)

## 1. WSL2 overview

- kind runs Kubernetes nodes as Docker containers.
- On Windows, Docker runs inside WSL2, so kind works through that.
- You need WSL2 (not WSL1) for Docker to work properly.
- kind officially supports WSL2 on Windows 10 build 19041+ [89].

## 2. Install Docker

If you already have Docker Desktop on Windows with WSL2 integration enabled, skip this.

```bash
# Check if Docker is already available
docker --version
```

If not installed, install Docker Engine inside WSL2:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL [https://download.docker.com/linux/ubuntu/gpg](https://download.docker.com/linux/ubuntu/gpg) -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] [https://download.docker.com/linux/ubuntu](https://download.docker.com/linux/ubuntu) $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Add your user to the docker group (avoids needing sudo for every docker command):

```bash
sudo usermod -aG docker $USER
newgrp docker
```

## 3. Install kubectl

```bash
curl -LO "[https://dl.k8s.io/release/$](https://dl.k8s.io/release/$)(curl -L -s [https://dl.k8s.io/release/stable.txt](https://dl.k8s.io/release/stable.txt))/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client
```

## 4. Install kind

Download the kind binary for your architecture and move it to your PATH.

```bash
# For AMD64 / x86_64 (most common)
[ $(uname -m) = x86_64 ] && curl -Lo ./kind [https://kind.sigs.k8s.io/dl/v0.33.0/kind-$](https://kind.sigs.k8s.io/dl/v0.33.0/kind-$)(uname)-amd64
# For ARM64
[ $(uname -m) = aarch64 ] && curl -Lo ./kind [https://kind.sigs.k8s.io/dl/v0.33.0/kind-$](https://kind.sigs.k8s.io/dl/v0.33.0/kind-$)(uname)-arm64

chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

This is the official installation method from the kind repo [94][99].

## 5. Verify installation

```bash
docker --version
kubectl version --client
kind version
```

All three should return a version number without errors.

## 6. WSL2-specific notes

- Docker Desktop on Windows must have "Use the WSL 2 based engine" enabled in settings.
- Your WSL2 distro must be set as a Docker Desktop integration target.
- If you installed Docker Engine directly inside WSL2 (not Docker Desktop), start it with `sudo service docker start`.
- kind works through the Docker socket, so as long as `docker ps` works, kind will work.

## 7. Troubleshooting

| Problem | Fix |
|---|---|
| `docker: command not found` | Docker not installed or not in PATH |
| `Cannot connect to the Docker daemon` | Docker isn't running, start it |
| `kind: command not found` | Binary not moved to /usr/local/bin or PATH issue |
| `kubectl: command not found` | kubectl not installed or not in PATH |
| Permission denied on docker commands | Add user to docker group, re-login |
