# Kubernetes Architecture

## 1. Introduction

Kubernetes architecture describes how different components work together to deploy, manage, and operate containerized applications.

A Kubernetes cluster consists of two main parts:

1. Control Plane
2. Worker Nodes

The Control Plane manages the Kubernetes cluster, while Worker Nodes run application workloads.

## 2. Kubernetes Cluster Architecture

A Kubernetes cluster contains multiple components that communicate with each other.

### Basic Architecture Diagram

```text
                 Kubernetes Cluster
                         |
          +--------------+--------------+
          |                             |
     Control Plane                 Worker Nodes
          |                             |
    +-----+------+              +-------+-------+
    |     |      |              |               |
 API   Scheduler Controller   Worker Node  Worker Node
Server             Manager       |               |
    |                             |               |
 etcd                         +---+---+       +---+---+
                              |  Pod  |       |  Pod  |
                              |       |       |       |
                              +-------+       +-------+
```

## 3. Main Components of Kubernetes Architecture

Kubernetes architecture has several important components.

### 3.1 Control Plane Components

The Control Plane manages the overall Kubernetes cluster.

Its main components are:

- API Server
- etcd
- Scheduler
- Controller Manager
- Cloud Controller Manager (when applicable)

### 3.2 Worker Node Components

Worker Nodes run containerized applications.

Their main components are:

- Kubelet
- Kube-proxy (when used)
- Container Runtime

Worker Nodes also contain Pods, which run application containers.

## 4. Control Plane

The Control Plane is responsible for managing the Kubernetes cluster.

It makes decisions about:

- Scheduling applications.
- Maintaining the desired state.
- Managing cluster resources.
- Monitoring workloads.
- Responding to cluster changes.

### Control Plane Components

| Component | Responsibility |
|---|---|
| API Server | Entry point for Kubernetes API requests |
| etcd | Stores cluster state and configuration |
| Scheduler | Selects nodes for new Pods |
| Controller Manager | Runs controllers to maintain desired state |
| Cloud Controller Manager | Integrates with cloud provider services |

## 5. Worker Nodes

Worker Nodes are machines that run application workloads.

Each Worker Node contains:

| Component | Responsibility |
|---|---|
| Kubelet | Communicates with the API Server and ensures Pods are running |
| Kube-proxy | Implements Service networking rules when deployed |
| Container Runtime | Runs containers |
| Pods | Run application containers |

## 6. How Kubernetes Architecture Works

Let's understand how Kubernetes deploys an application.

### Step 1: User Sends a Request

A user creates a Kubernetes Deployment using kubectl.

Example:

```bash
kubectl create deployment nginx --image=nginx
```

### Step 2: API Server Receives the Request

The API Server receives the request and validates it.

### Step 3: etcd Stores Cluster Data

The API Server stores the required cluster information in etcd.

### Step 4: Scheduler Selects a Worker Node

The Scheduler identifies a suitable Worker Node for the new Pod.

### Step 5: Kubelet Creates the Pod

The Kubelet on the selected Worker Node receives the Pod assignment and works with the container runtime to ensure the Pod is running.

### Step 6: Container Runtime Runs the Container

The container runtime downloads the image if needed and starts the application container.

### Step 7: Application Runs

The application runs inside the Pod on the Worker Node.

## 7. Kubernetes Architecture Workflow Diagram

```text
       User / Administrator
                |
                |
             kubectl
                |
                v
          +------------+
          | API Server |
          +------------+
                |
                v
          +------------+
          |    etcd    |
          +------------+
                |
                v
          +------------+
          | Scheduler  |
          +------------+
                |
                v
        Select Worker Node
                |
                v
          +------------+
          |  Kubelet   |
          +------------+
                |
                v
       +------------------+
       | Container Runtime|
       +------------------+
                |
                v
          +------------+
          |    Pod     |
          +------------+
                |
                v
        Application Running
```

## 8. Kubernetes Cluster Communication

Different components communicate through the Kubernetes API.

Important communication points:

- kubectl communicates with the API Server.
- Control Plane components interact with the API Server.
- Kubelets communicate with the API Server.
- The API Server communicates with etcd.
- Kubelet communicates with the container runtime.
- Pods communicate over the cluster network.

The API Server is the central management interface for the Kubernetes cluster.

## 9. Single-Node vs Multi-Node Cluster

### Single-Node Cluster

A single-node cluster runs Control Plane and application workloads on one machine.

It is commonly used for learning and local development.

Examples:

- Minikube
- Single-node kubeadm cluster

### Multi-Node Cluster

A multi-node cluster uses multiple machines.

It generally contains:

- Control Plane Nodes.
- Worker Nodes.

It is commonly used for production workloads and distributed applications.

## 10. Kubernetes Architecture in Cloud Platforms

Cloud providers offer managed Kubernetes services.

| Cloud Provider | Service |
|---|---|
| AWS | Amazon EKS |
| Azure | Azure Kubernetes Service (AKS) |
| Google Cloud | Google Kubernetes Engine (GKE) |

In managed Kubernetes services, the cloud provider manages some or all of the Control Plane operations, depending on the service.

Worker Node management responsibilities vary depending on the selected configuration.

## 11. Important Kubernetes Commands

Check cluster information:

```bash
kubectl cluster-info
```

List cluster nodes:

```bash
kubectl get nodes
```

Check running Pods:

```bash
kubectl get pods -A
```

View cluster resources:

```bash
kubectl get all -A
```

Describe a node:

```bash
kubectl describe node <node-name>
```

View detailed Pod information:

```bash
kubectl describe pod <pod-name>
```

## 12. Interview Questions

**Q1. Explain Kubernetes architecture.**

Kubernetes architecture consists of a Control Plane and Worker Nodes. The Control Plane manages the cluster, while Worker Nodes run application workloads inside Pods.

**Q2. What are the main components of Kubernetes architecture?**

The main components include API Server, etcd, Scheduler, Controller Manager, Kubelet, Kube-proxy, and Container Runtime.

**Q3. What is the role of the API Server?**

The API Server is the central interface through which users and Kubernetes components interact with the cluster.

**Q4. What is the role of etcd?**

etcd is a distributed key-value store that stores Kubernetes cluster data and state.

**Q5. What is the role of the Scheduler?**

The Scheduler selects a suitable Worker Node for newly created Pods.

**Q6. What is the difference between Control Plane and Worker Node?**

The Control Plane manages the cluster, while Worker Nodes run application workloads.

**Q7. How does Kubernetes deploy an application?**

A user submits a Deployment request through kubectl. The API Server processes it, the Scheduler selects a node, and the Kubelet works with the container runtime to start the application.

**Q8. Can a Kubernetes cluster have multiple Worker Nodes?**

Yes. A Kubernetes cluster can have multiple Worker Nodes to distribute application workloads.

## 13. Summary

Kubernetes architecture is based on two major parts:

1. Control Plane – Manages the cluster.
2. Worker Nodes – Run application workloads.

The API Server acts as the central communication interface, etcd stores cluster data, the Scheduler selects nodes, and Kubelet ensures Pods are running.

Understanding Kubernetes architecture is essential before learning individual Kubernetes components.

---