Difference b/w docker & k8s 
----------------------
Docker --------> container platform
k8s    ------> container orchestration platform

4 Main Problems with Docker
------------------------
1. No Auto-Healing
Containers have a short life and can crash or get killed anytime. If a container stops, the app goes down. In a big setup with thousands of servers, an engineer cannot manually check docker ps and restart containers every time. We need auto-healing so containers restart themselves automatically without human help.
2. No Auto-Scaling
When user traffic suddenly increases, one container is not enough. With basic Docker, you have to manually create more containers (1 to N) to handle the load. We need auto-scaling to increase or decrease containers automatically based on traffic.
3. Single-Host Dependency
Docker runs containers on a single machine. If that one host server crashes or goes down, all the containers running on it also go down.
4. Minimal Enterprise Features
Docker is a simple, basic tool. By default, it does not give you advanced enterprise features like automated updates without downtime, built-in load balancing, or advanced security management.


How Kubernetes (K8s) Solves Docker's 4 Problems
--------------------------------------------
Kubernetes solves all four production limitations of standalone Docker:
1. Auto-Healing
Kubernetes constantly watches the health of your containers (Pods) using its Control Plane (API Server and Controller Manager). If a container crashes or gets deleted, Kubernetes automatically restarts or recreates it without any manual help.
2. No Single-Host Dependency (Cluster Architecture)
Instead of relying on one machine, Kubernetes runs as a cluster (a group of servers/nodes) using a Control Plane (Master) and Worker Node architecture. If one worker node crashes, Kubernetes automatically moves the containers to another healthy node in the cluster.
3. Auto-Scaling
Kubernetes uses Deployments and ReplicaSets to manage multiple copies (replicas) of your app from 1 to N. With the Horizontal Pod Autoscaler (HPA), Kubernetes automatically increases or decreases the number of replicas based on CPU, memory, or user traffic.
4. Enterprise-Level Support
Kubernetes is inspired by Borg, Google's internal enterprise container orchestration system. Because of this foundation, Kubernetes comes built-in with production-grade features like zero-downtime rolling updates, self-healing, built-in load balancing, secret management, and role-based access control (RBAC).


So, the matter completely about the what is the difference b/w docker & k8s

k8s Architecture
===================
1. Control Plane (Master Node)

   The Control Plane manages the cluster state, schedules containers, and handles auto-healing and scaling.
• kube-apiserver (API Server): The front door of Kubernetes. Every command (kubectl), UI request, and internal component talks to the API Server.
• etcd: A fast, distributed key-value database that stores all cluster data, configuration, and current state (the "brain's memory").
• kube-scheduler: Watches for newly created Pods with no assigned node and picks the best healthy Worker Node to run them on (based on CPU, memory, and rules).
• kube-controller-manager: Runs background control loops that constantly watch the cluster and fix issues (e.g., if a Pod dies, the Node/ReplicaSet controller ensures a new one is created).
• cloud-controller-manager: Connects your cluster to your cloud provider's API (AWS, Azure, GCP) to manage cloud load balancers, storage volumes, and nodes. (Only used in cloud environments).


. Worker Nodes

Worker Nodes are the machines (virtual or physical) where your actual containerized applications run.
• kubelet: An agent running on every Worker Node. It talks to the API Server, receives Pod instructions, and makes sure the containers inside those Pods are running and healthy.
• kube-proxy: Manages network rules on each node so Pods can communicate with each other and receive traffic from outside the cluster.
• Container Runtime: The underlying software responsible for pulling images and running containers (e.g., containerd, CRI-O).
• Pod: The smallest deployable unit in Kubernetes. A Pod wraps one or more tightly coupled containers along with shared storage and a unique IP address.


what is Dockershim
-----------------
 Dockershim was a built-in translation layer (adapter) inside the Kubernetes kubelet that allowed Kubernetes to communicate with Docker Engine
  Kubernetes introduced the CRI (Container Runtime Interface) standard so it could plug into any container runtime. Since Docker was built before CRI existed and didn't support it natively, Kubernetes built dockershim as a bridge to translate CRI calls into Docker API calls.
  








