 Kubernetes Architecture Explained

Concepts are additions for exam depth. Kubernetes 1.30.

## Table of contents
1. [Why Kubernetes exists](#1-why-kubernetes-exists)
2. [The big picture](#2-the-big-picture)
3. [Nodes](#3-nodes)
4. [Pods](#4-pods)
5. [Control plane components](#5-control-plane-components)
6. [Worker node components](#6-worker-node-components)
7. [End-to-end flow: `kubectl create pod`](#7-end-to-end-flow-creating-a-pod)
8. [End-to-end flow: `kubectl get pods`](#8-end-to-end-flow-reading-data)
9. [Cheat sheet](#9-cheat-sheet)
10. [Beyond the video](#10-beyond-the-video)
11. [Exam tips and takeaways](#11-exam-tips-and-takeaways)
12. [Self-check questions](#12-self-check-questions)

---

## 1. Why Kubernetes exists
- We use Kubernetes to **host applications in containers** and keep them running.
- Containers run on **worker nodes**, because that's where the real work happens.
- Something must decide where containers run and keep them healthy. That is the **control plane**.

## 2. The big picture

```
                         +------------------ CONTROL PLANE ------------------+
   You (kubectl) ------> |  kube-apiserver  <--->  etcd                      |
                         |       ^   ^                                       |
                         |       |   +--- kube-scheduler                     |
                         |       +------- kube-controller-manager            |
                         +----------------------|----------------------------+
                                                |
                  +-----------------------------+-----------------------------+
                  |                                                           |
        +---------v----------+                                    +-----------v--------+
        |   WORKER NODE 1    |                                    |   WORKER NODE 2    |
        |  kubelet           |                                    |  kubelet           |
        |  kube-proxy        |                                    |  kube-proxy        |
        |  [Pod] [Pod]       |                                    |  [Pod] [Pod]       |
        +--------------------+                                    +--------------------+
```

**Analogy from the video:**
- Control plane = the board of directors. It gives instructions but does no ground work.
- Worker nodes = the teams doing the actual work.

## 3. Nodes
- A **node** is a machine (usually a VM) that runs Kubernetes components or workloads.
- **Control plane node** (formerly "master node"): runs the administrative components.
- **Worker node**: runs your application Pods.
- In production, the control plane is usually **more than one node** for high availability.

## 4. Pods
- A **Pod** wraps one or more containers. Containers can't run in Kubernetes on their own.
- Pod = **the smallest deployable unit** in Kubernetes.
- Analogy: the pod is the protective sack around the baby (the container).
- Normally **one container per Pod**. Multiple containers are used for:
  - helper (sidecar) containers,
  - monitoring agents,
  - init containers (covered in later videos).
- Containers in a Pod **share the Pod's resources**.
- Other objects, such as Deployments, ReplicaSets and Services, build on top of Pods.

## 5. Control plane components

| Component | Role | Key facts |
|---|---|---|
| **kube-apiserver** | The front door and center of the control plane | Every request from clients goes through it first. It authenticates, validates, then talks to the other components. |
| **etcd** | Key-value data store holding the **entire cluster state** | Stores nodes, Pods, configuration, secrets. **Only the API server** reads from and writes to it. |
| **kube-scheduler** | Decides which node a new Pod runs on | Considers CPU, memory, disk, resource requests and limits, and more. It **doesn't start Pods**. It only picks a node. |
| **kube-controller-manager** | Runs many controllers (node, namespace, deployment and others) | Constantly watches objects and tries to keep them healthy. If a Pod goes down, the controllers act to restore it. |

### kube-apiserver
- The **only** component other components talk to. Everything else sends its information to the API server, and the **API server makes the decisions**.
- Request handling order: **authenticate** (who are you?), **authorize and validate** (can you do this, and is the request valid?), then process.

### etcd
- A **NoSQL, schema-less** key-value store. Data is stored as documents (JSON-like), in key and value pairs.
- Contrast with a relational database (RDBMS): it has fixed rows and columns, so adding a new field means altering the table. A key-value store lets each record have different fields.
- Every change in the cluster is written to etcd immediately.
- It must be **always available**, and so must all control plane components.

### kube-scheduler
- Continuously watches for Pods that need a node.
- Picks the best-fit node based on resources and constraints, then reports the choice to the API server.

### kube-controller-manager
- A bundle of controllers in one process.
- Its job: make sure the **actual state matches the desired state**.

## 6. Worker node components

| Component | Role |
|---|---|
| **kubelet** | A node agent on **every** worker node. Receives instructions from the API server, acts on them (create or delete Pods), and reports back. It's the link between the worker and the control plane. |
| **kube-proxy** | Handles networking on the node. Creates **iptables rules** so Pods and Services can communicate. |

## 7. End-to-end flow: creating a Pod

Example command: `kubectl run nginx --image=nginx`

1. The user runs `kubectl`, which sends the request to the **API server**.
2. The API server **authenticates** and **validates** it.
3. The API server writes the new Pod entry to **etcd**. etcd stores a record, and doesn't create the Pod itself.
4. etcd confirms to the API server.
5. The **scheduler**, which is always watching, sees a Pod with no node assigned.
6. It picks a suitable node and tells the **API server**.
7. The API server contacts the **kubelet** on that node and asks it to run the Pod.
8. The kubelet starts the Pod and reports back to the API server.
9. The API server updates **etcd** with the new state.
10. The API server returns the result to the **user**.

```
kubectl -> API server -> etcd (record Pod)
           API server <- scheduler (best node: node-a)
           API server -> kubelet on node-a (run it)
           API server <- kubelet (done)
           API server -> etcd (update) -> kubectl (success)
```

**Rule to remember:** the scheduler and kubelet never talk to each other directly. The API server sits in the middle of everything.

## 8. End-to-end flow: reading data

Example command: `kubectl get pods`

1. kubectl sends the request to the API server.
2. The API server authenticates and validates it.
3. It reads the answer from **etcd**. It does not ask each node.
4. It returns the result to the user.

This works because etcd holds every detail about the cluster.

## 9. Cheat sheet

| Question | Answer |
|---|---|
| Who is the entry point? | kube-apiserver |
| Who stores cluster state? | etcd |
| Who talks to etcd? | Only the API server |
| Who picks the node for a Pod? | kube-scheduler |
| Who actually starts the Pod? | kubelet |
| Who restarts or replaces unhealthy objects? | kube-controller-manager (controllers) |
| Who sets up Pod and Service networking rules? | kube-proxy |
| Smallest deployable unit? | Pod |
| Which components run on every worker? | kubelet and kube-proxy |
| Which tool do admins use? | kubectl |

##

Key areas in CKA.

- **Container runtime:** every node, including workers, needs a runtime such as containerd. The kubelet asks the runtime to run the containers. Docker Engine isn't used directly by Kubernetes anymore.
- **Static Pods:** on kubeadm clusters, the control plane components run as **static Pods**with manifests in `/etc/kubernetes/manifests` on the control plane node. This matters for troubleshooting.
- **Scheduling nuance:** the scheduler and kubelet **watch** the API server for changes. The video's request and response flow is a simplified picture of that.
- **Cloud controller manager:** on cloud-hosted clusters, an extra component handles cloud-specific logic like load balancers.
- **Terminology:** "master node" is the older term. Prefer "control plane node" and use it in your notes.
- **Troubleshooting map:**
  - Pod stuck in `Pending` usually points to the scheduler or resource problems.
  - Pod assigned but not running points to the kubelet or the container runtime.
  - `kubectl` can't connect points to the API server, or your kubeconfig.
  - Cluster state looks lost or inconsistent points to etcd.
