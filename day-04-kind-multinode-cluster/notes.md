# Day 4: Kubernetes Multi-Node Cluster with kind

> Covers kind, single-node and multi-node clusters, and kubectl contexts.

## Table of contents
1. [Why a local cluster](#1-why-a-local-cluster)
2. [What is kind](#2-what-is-kind)
3. [Prerequisites](#3-prerequisites)
4. [Single-node cluster](#4-single-node-cluster)
5. [Multi-node cluster](#5-multi-node-cluster)
6. [kubectl contexts](#6-kubectl-contexts)
7. [Cheat sheet](#7-cheat-sheet)
8. [Troubleshooting](#8-troubleshooting)
9. [Exam tips](#9-exam-tips)
10. [Self-check questions](#10-self-check-questions)

## 1. Why a local cluster

- Managed services (EKS, AKS, GKE) hide the control plane, so you can't troubleshoot it.
- A local cluster (kind, Minikube, k3s) gives you full access to every component.
- For CKA, you need to practice on a cluster you fully control.

## 2. What is kind

- kind = Kubernetes in Docker.
- It runs each Kubernetes node as a Docker container.
- A "multi-node" cluster is just several Docker containers acting as separate nodes.
- kind is popular because it's fast and easy to set up.

## 3. Prerequisites

- Docker installed and running.
- kind binary installed.
- kubectl installed.

Check:
```bash
docker --version
kind version
kubectl version --client
```

## 4. Single-node cluster

By default, `kind create cluster` makes one node that acts as both control plane and worker.

```bash
kind create cluster --image kindest/node:v1.33.1 --name cka-cluster1
```

Verify:
```bash
kubectl cluster-info --context kind-cka-cluster1
kubectl get nodes
```

You'll see one node, role `control-plane`, status `Ready`.

## 5. Multi-node cluster

A config file tells kind how many nodes and what roles.

```bash
nano config.yaml
# paste the yaml from config.yaml in this folder
kind create cluster --config=config.yaml
```

kind then:
- pulls the node image
- prepares the nodes
- starts the control plane
- installs a CNI (network plugin)
- installs a storage class
- joins the worker nodes to the control plane

Verify:
```bash
kubectl get nodes
```

You should see 3 nodes: 1 control-plane, 2 workers, all `Ready`.

## 6. kubectl contexts

When you have more than one cluster, kubectl needs to know which one to talk to.

```bash
kubectl config get-contexts
```

The `*` marks the current context.

Switch:
```bash
kubectl config use-context kind-cka-cluster1
kubectl get nodes   # shows 1 node
kubectl config use-context kind-cka-cluster2
kubectl get nodes   # shows 3 nodes
```

## 7. Cheat sheet

| Task | Command |
|---|---|
| Create single-node cluster | `kind create cluster --name X` |
| Create multi-node cluster | `kind create cluster --config=config.yaml` |
| List clusters | `kind get clusters` |
| Delete cluster | `kind delete cluster --name X` |
| List contexts | `kubectl config get-contexts` |
| Switch context | `kubectl config use-context <name>` |
| Show nodes | `kubectl get nodes` |
| Cluster info | `kubectl cluster-info` |

## 8. Troubleshooting

- `localhost:8080 refused` → no kubeconfig set, or cluster not created yet.
- Cluster creation stuck on "Ensuring node image" → Docker is pulling a large image, wait or check network.
- `kubectl get nodes` shows wrong cluster → you're on the wrong context, switch it.
- Node stuck in `NotReady` → CNI didn't install, check `kubectl get pods -n kube-system`.

## 9. Exam tips

- Always check which context you're on before starting a task.
- The CKA exam gives you the context-switch command, but you must run it.
- Read every question's context line carefully, it's a common trap.
- kind is a local tool, not a production cluster, but it's ideal for practice.

## 10. Self-check questions

1. What does kind use to run Kubernetes nodes?
2. How many nodes does the default `kind create cluster` give you?
3. What does the `nodes` field in config.yaml control?
4. What command switches between clusters?
5. Why is a local cluster better for CKA practice than a managed service?
