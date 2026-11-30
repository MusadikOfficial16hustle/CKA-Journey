# CKA-Journey
A hands-on, learn-in-public record of my preparation for the Certified Kubernetes Administrator (CKA) exam. It starts from container fundamentals and builds up to running and troubleshooting real clusters.

Why this repo exists
The CKA is a practical, command-line exam. Reading about Kubernetes isn't enough, so this repo is built around doing: every concept is practised in a terminal, written down in my own words, and tested by breaking things and fixing them.

What you'll find here
Concept notes: plain-language explanations written for beginners.

Command references: the Docker and kubectl commands I actually use, with what each flag does.

Manifests: YAML files for Pods, Deployments, Services and more, ready to apply.

Lab walkthroughs: step-by-step exercises with expected output.

Troubleshooting logs: real errors I hit, the root cause, and the fix.

Exam tips: speed techniques, shortcuts and common traps.

Each day lives in its own folder so topics stay isolated and easy to revisit.

Topics covered
The learning path follows the official CKA exam domains.

Container fundamentals: images, layers, registries, Dockerfiles, tagging, pushing and pulling.

Cluster architecture, installation and configuration: control plane and worker node components, kubeadm, RBAC, etcd backup and restore, upgrades.

Workloads and scheduling: Pods, Deployments, ReplicaSets, rolling updates, ConfigMaps, Secrets, resource limits, taints, tolerations, affinity.

Services and networking: Services, DNS, Ingress, Gateway API, Network Policies, CNI.

Storage: volumes, PersistentVolumes, PersistentVolumeClaims, StorageClasses.

Troubleshooting: node and cluster failures, application issues, logs, events and networking problems.

Learning approach
Understand the why. Know what problem each component solves before memorising commands.

Do it by hand. Type every command and write every manifest, instead of copy-pasting.

Break it on purpose. Introduce failures, then diagnose with describe, logs and events.

Write it down. If I can't explain it simply, I haven't learned it yet.

Speed matters. Practise imperative commands and kubectl explain so I'm not stuck on syntax during the exam.

Tools and environment
Docker for building and running containers

Kubernetes via a local cluster (such as minikube or kind) and kubeadm-based practice clusters

kubectl as the main interface

Linux terminal (WSL2 on Windows)

Git and GitHub for version control

How to use this repo
bash
git clone https://github.com/MusadikOfficialhustle16/cka-journey.git
cd cka-journey
Open any day folder, read notes.md first, then try the commands and manifests yourself. Doing the exercises is where the learning happens.

Resources
Kubernetes official documentation: the only documentation allowed during the exam, so get comfortable navigating it.

CNCF CKA program page: official exam details and curriculum.

Docker documentation

Tech Tutorials with Piyush: CKA Full Course: the course I'm following.

Contributing and feedback
Spotted a mistake or have a better way to explain something? Open an issue or a pull request. Corrections are welcome.

Disclaimer
These notes reflect my own understanding while learning. They are not official study material, and exam content changes over time, so always check the current curriculum on the CNCF site.
