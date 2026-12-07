# Day 4 Commands

## Check tools
docker --version
kind version
kubectl version --client

## Single-node cluster
kind create cluster --image kindest/node:v1.33.1 --name cka-cluster1
kubectl cluster-info --context kind-cka-cluster1
kubectl get nodes

## Multi-node cluster
nano config.yaml
kind create cluster --config=config.yaml
kubectl get nodes

## Contexts
kubectl config get-contexts
kubectl config use-context kind-cka-cluster1
kubectl get nodes
kubectl config use-context kind-cka-cluster2
kubectl get nodes

## Cleanup
kind delete cluster --name cka-cluster1
kind delete cluster --name cka-cluster2
