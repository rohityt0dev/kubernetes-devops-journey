# Kubernetes Components

## 1. Introduction

Kubernetes consists of multiple components that work together to manage containerized applications.

These components are divided into two main categories:

1. Control Plane Components
2. Worker Node Components

Each component has a specific responsibility in managing the Kubernetes cluster.

## 2. Kubernetes Components Architecture

```text
                 Kubernetes Cluster
                         |
          +--------------+--------------+
          |                             |
     Control Plane                 Worker Node
          |                             |
    +-----+------+                +-----+------+
    |     |      |                |     |      |
 API   etcd  Scheduler         Kubelet Kube-  Container
Server                              proxy Runtime
    |
Controller Manager
```

## 3. Control Plane Components

The Control Plane manages the overall Kubernetes cluster.

It contains the following components.

### 3.1 API Server (kube-apiserver)

The API Server is the main entry point for communication with the Kubernetes cluster.

It exposes the Kubernetes API and processes requests from users and other components.

**Responsibilities:**

- Accepts API requests.
- Validates requests.
- Authenticates and authorizes requests.
- Updates cluster information.
- Communicates with etcd.
- Provides access to Kubernetes resources.

**Example command:**

```bash
kubectl get nodes
```

In this command, kubectl sends a request to the API Server to retrieve node information.

### 3.2 etcd

etcd is a distributed key-value store used by Kubernetes to store cluster data.

It stores information about the desired and current state of Kubernetes resources.

**Responsibilities:**

- Stores cluster configuration.
- Stores resource information.
- Stores cluster state.
- Supports reliable data storage.
- Provides data consistency.

**Important:** etcd is a critical component of the Kubernetes Control Plane. Regular backups are important for cluster recovery.

### 3.3 Scheduler (kube-scheduler)

The Scheduler is responsible for selecting a suitable Worker Node for newly created Pods that do not already have a node assigned.

**Responsibilities:**

- Identifies unscheduled Pods.
- Evaluates available Worker Nodes.
- Considers resource requirements.
- Considers scheduling constraints.
- Selects a suitable node.

**Example:**

Suppose a Kubernetes cluster has three Worker Nodes:

- Worker Node 1: High CPU usage.
- Worker Node 2: Available resources.
- Worker Node 3: Insufficient memory.

The Scheduler evaluates the available resources and scheduling requirements before selecting a suitable node.

**Important:** The Scheduler selects the node. The Kubelet on that node works with the container runtime to start the Pod.

### 3.4 Controller Manager (kube-controller-manager)

The Controller Manager runs different controllers that continuously monitor the cluster and work to maintain the desired state.

**Responsibilities:**

- Monitors Kubernetes resources.
- Maintains the desired number of replicas.
- Detects differences between desired and current state.
- Takes corrective actions.

**Example:**

Suppose a Deployment requires three Pod replicas.

If one Pod becomes unavailable, the relevant controllers work to maintain the desired replica count.

Some important controllers include:

- Node Controller
- Deployment-related ReplicaSet Controller
- Job Controller
- Namespace Controller
- EndpointSlice Controller

### 3.5 Cloud Controller Manager

The Cloud Controller Manager integrates Kubernetes with supported cloud provider APIs.

It is used in cloud environments where cloud-specific functionality is required.

**Responsibilities:**

- Manages cloud infrastructure integration.
- Helps manage cloud-backed load balancers.
- Supports cloud-related node information.
- Integrates with cloud networking and storage functionality where supported.

**Example:**

In AWS environments, cloud integration can help Kubernetes provision cloud load balancers and other supported resources.

## 4. Worker Node Components

Worker Nodes run containerized applications inside Pods.

Each Worker Node contains important components.

### 4.1 Kubelet

Kubelet is an agent that runs on every Worker Node.

It communicates with the API Server and ensures that the Pods assigned to its node are running as expected.

**Responsibilities:**

- Registers the node with the cluster.
- Receives Pod specifications.
- Works with the container runtime.
- Monitors Pod and container health.
- Reports node and Pod status to the API Server.

**Important:** Kubelet does not create containers directly. It communicates with the container runtime through the Container Runtime Interface (CRI).

### 4.2 Kube-proxy

Kube-proxy is a network component that runs on nodes in many Kubernetes cluster configurations.

It implements Service networking by maintaining network rules that allow traffic to reach the appropriate backend Pods.

**Responsibilities:**

- Implements Service networking.
- Supports traffic forwarding to backend Pods.
- Maintains network rules.
- Supports cluster-internal Service communication.

**Important:** Some Kubernetes networking implementations provide Service proxy functionality without kube-proxy.

### 4.3 Container Runtime

The Container Runtime is responsible for running containers.

Kubernetes communicates with the container runtime through the Container Runtime Interface (CRI).

Common container runtimes include:

- containerd
- CRI-O

**Responsibilities:**

- Downloads container images.
- Creates containers.
- Starts and stops containers.
- Manages container execution.

**Important:** Docker Engine is not directly used as a Kubernetes runtime through CRI in modern Kubernetes. Docker-built images can still run in Kubernetes when they are compatible with the supported image format.

## 5. Pod

A Pod is the smallest deployable unit in Kubernetes.

A Pod contains one or more containers that share network resources and can share storage volumes.

**Example:**

```bash
kubectl run nginx --image=nginx
```

This command creates a Pod running an Nginx container.

Check Pods:

```bash
kubectl get pods
```

## 6. Kubernetes Components Summary

| Component | Location | Main Responsibility |
|---|---|---|
| API Server | Control Plane | Processes API requests |
| etcd | Control Plane | Stores cluster data |
| Scheduler | Control Plane | Selects nodes for Pods |
| Controller Manager | Control Plane | Maintains desired state |
| Cloud Controller Manager | Control Plane | Cloud integration |
| Kubelet | Worker Node | Ensures assigned Pods run |
| Kube-proxy | Worker Node | Implements Service networking |
| Container Runtime | Worker Node | Runs containers |
| Pod | Worker Node | Runs application containers |

## 7. Practical Kubernetes Commands

### Check cluster information

```bash
kubectl cluster-info
```

### List nodes

```bash
kubectl get nodes
```

### List all Pods

```bash
kubectl get pods -A
```

### Check system Pods

```bash
kubectl get pods -n kube-system
```

### Describe a node

```bash
kubectl describe node <node-name>
```

### View cluster resources

```bash
kubectl get all -A
```

### Check Kubernetes events

```bash
kubectl get events -A
```

### Check component status

```bash
kubectl get componentstatuses
```

**Note:** `kubectl get componentstatuses` is deprecated and may not work in modern Kubernetes versions. Use cluster health checks, system Pod status, and monitoring tools instead.

## 8. Interview Questions

**Q1. What are the main Kubernetes components?**

Kubernetes components are divided into Control Plane and Worker Node components.

**Q2. What is the role of the API Server?**

The API Server is the central communication interface for Kubernetes. It processes API requests and validates resource operations.

**Q3. What is etcd?**

etcd is a distributed key-value store used to store Kubernetes cluster data.

**Q4. What is the role of the Scheduler?**

The Scheduler selects a suitable Worker Node for newly created Pods.

**Q5. What is the role of Controller Manager?**

The Controller Manager runs controllers that monitor cluster resources and help maintain the desired state.

**Q6. What is Kubelet?**

Kubelet is an agent running on each Worker Node that ensures assigned Pods are running as expected.

**Q7. What is Kube-proxy?**

Kube-proxy implements Kubernetes Service networking by maintaining network rules that direct traffic to backend Pods.

**Q8. What is a Container Runtime?**

A Container Runtime is responsible for downloading images and creating and running containers.

**Q9. What is the difference between Kubelet and Kube-proxy?**

Kubelet manages Pod execution on a Worker Node, while Kube-proxy implements Service networking.

**Q10. What is the difference between API Server and Scheduler?**

The API Server processes Kubernetes API requests, while the Scheduler selects suitable nodes for unscheduled Pods.

## 9. Summary

Kubernetes components work together to manage containerized applications.

Control Plane components manage the cluster, while Worker Node components run application workloads.

Understanding each component is important for Kubernetes administration, troubleshooting, and DevOps engineering.

---
