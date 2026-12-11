# Kubernetes Worker Nodes

## 1. Introduction

Worker Nodes are machines in a Kubernetes cluster that run containerized applications.

A Worker Node can be a physical machine or a virtual machine.

The Control Plane manages the cluster, while Worker Nodes execute application workloads.

Worker Nodes contain the following major components:

1. Kubelet
2. Kube-proxy
3. Container Runtime
4. Pods

## 2. Worker Node Architecture

```text
                Kubernetes Cluster
                       |
                 Control Plane
                       |
                  API Server
                       |
                 Worker Node
                       |
          +------------+------------+
          |            |            |
       Kubelet     Kube-proxy   Container Runtime
          |            |            |
          +------------+------------+
                       |
                      Pods
                       |
              +--------+--------+
              |                 |
          Nginx Pod          App Pod
              |                 |
          Container          Container
```

## 3. Main Worker Node Components

### 3.1 Kubelet

Kubelet is an agent that runs on every Worker Node.

It communicates with the API Server and ensures that the Pods assigned to its node are running as expected.

**Responsibilities:**

- Registers the Worker Node with the cluster.
- Receives Pod specifications.
- Ensures assigned Pods are running.
- Communicates with the container runtime.
- Monitors container and Pod health.
- Reports node and Pod status to the API Server.

**Example:**

If the Control Plane assigns an Nginx Pod to a Worker Node, Kubelet works with the container runtime to start the Pod.

**Important:** Kubelet does not schedule Pods. Scheduling is the responsibility of the Scheduler.

### 3.2 Kube-proxy

Kube-proxy is a networking component that runs on nodes in many Kubernetes cluster configurations.

It implements Service networking by maintaining network rules that direct traffic to appropriate backend Pods.

**Responsibilities:**

- Implements Kubernetes Service networking.
- Supports traffic forwarding to backend Pods.
- Maintains network rules.
- Supports communication through ClusterIP Services.

**Important:** Some Kubernetes networking implementations replace kube-proxy with their own Service proxy functionality.

### 3.3 Container Runtime

The Container Runtime is responsible for running containers on Worker Nodes.

Kubernetes communicates with the container runtime using the Container Runtime Interface (CRI).

**Common Container Runtimes:**

- containerd
- CRI-O

**Responsibilities:**

- Downloads container images.
- Creates containers.
- Starts containers.
- Stops containers.
- Manages container execution.

**Important:** Kubernetes does not require Docker Engine as its container runtime. Docker-built container images can still run on Kubernetes using compatible runtimes.

## 4. What is a Pod?

A Pod is the smallest deployable unit in Kubernetes.

A Pod contains one or more containers that share network resources and can share storage volumes.

Most commonly, a Pod runs one application container.

**Example:**

```bash
kubectl run nginx --image=nginx
```

Check the Pod:

```bash
kubectl get pods
```

View detailed information:

```bash
kubectl describe pod nginx
```

## 5. How Worker Nodes Work

Let's understand how an application runs on a Worker Node.

### Step 1: User Creates a Deployment

```bash
kubectl create deployment nginx --image=nginx
```

### Step 2: API Server Receives the Request

The API Server validates the request and stores the updated cluster state in etcd.

### Step 3: Scheduler Selects a Worker Node

The Scheduler selects a suitable Worker Node for the Pod.

### Step 4: Kubelet Receives Pod Information

The Kubelet on the selected Worker Node observes the assigned Pod specification.

### Step 5: Container Runtime Starts the Container

Kubelet communicates with the container runtime to download the image if needed and start the container.

### Step 6: Pod Starts Running

The application runs inside the Pod.

### Step 7: Kubelet Reports Status

Kubelet reports relevant Pod and node status to the API Server.

## 6. Worker Node Registration

When a Worker Node joins a Kubernetes cluster, it registers itself with the Control Plane.

Kubelet plays an important role in this process.

Check registered nodes:

```bash
kubectl get nodes
```

Example output:

```text
NAME       STATUS   ROLES           AGE   VERSION
master     Ready    control-plane   10d   v1.31.0
worker-1   Ready    <none>          10d   v1.31.0
worker-2   Ready    <none>          10d   v1.31.0
```

**Note:** The output is an example. Actual node names, roles, and versions depend on your cluster.

## 7. Worker Node Status

Kubernetes uses different node conditions to report node health.

Common statuses include:

| Status | Meaning |
|---|---|
| Ready | Node is healthy and available for scheduling |
| NotReady | Node is not currently healthy or ready |
| SchedulingDisabled | Node has been cordoned |
| Unknown | Node status cannot be determined |

Check node status:

```bash
kubectl get nodes
```

View detailed node information:

```bash
kubectl describe node <node-name>
```

## 8. Practical Kubernetes Commands

### List all nodes

```bash
kubectl get nodes
```

### Display node details

```bash
kubectl describe nodes
```

### Check node resources

```bash
kubectl top nodes
```

Note: This command requires the Kubernetes Metrics API, commonly provided by Metrics Server.

### Check Pods running on each node

```bash
kubectl get pods -A -o wide
```

### Check system Pods

```bash
kubectl get pods -n kube-system
```

### Check cluster events

```bash
kubectl get events -A
```

### View node labels

```bash
kubectl get nodes --show-labels
```

## 9. Worker Node Troubleshooting

### Problem 1: Node Status is NotReady

Check node status:

```bash
kubectl get nodes
```

Describe the node:

```bash
kubectl describe node <node-name>
```

Possible causes:

- Kubelet is not running.
- Container runtime is unavailable.
- Network connectivity problems.
- Disk pressure.
- Memory pressure.
- Certificate problems.

On a Linux node using systemd, check Kubelet:

```bash
sudo systemctl status kubelet
```

Check Kubelet logs:

```bash
sudo journalctl -u kubelet -f
```

### Problem 2: Pods Are Not Starting

Check Pods:

```bash
kubectl get pods -A
```

Describe the affected Pod:

```bash
kubectl describe pod <pod-name>
```

Possible causes:

- ImagePullBackOff.
- Insufficient resources.
- Container runtime issues.
- Scheduling problems.
- Storage mount problems.

### Problem 3: Container Runtime Not Working

Check containerd:

```bash
sudo systemctl status containerd
```

Check its logs:

```bash
sudo journalctl -u containerd -f
```

Note: These commands apply to Linux nodes using containerd and systemd. The runtime and service configuration can vary.

### Problem 4: Node Has Disk Pressure

Check disk usage:

```bash
df -h
```

Check memory:

```bash
free -h
```

Check disk usage by directory:

```bash
du -sh /var/lib/containerd
```

Possible causes:

- Large container images.
- Excessive container logs.
- Insufficient disk capacity.
- Unused container data.

## 10. Important Worker Node Operations

### Cordon a Node

Prevents new Pods from being scheduled on the node.

```bash
kubectl cordon <node-name>
```

### Uncordon a Node

Allows new Pods to be scheduled again.

```bash
kubectl uncordon <node-name>
```

### Drain a Node

Evicts eligible Pods so the node can be maintained.

```bash
kubectl drain <node-name> --ignore-daemonsets
```

Note: Drain can be blocked by PodDisruptionBudgets, local storage, or other constraints. Review the impact before running it.

## 11. Worker Node vs Control Plane

| Control Plane | Worker Node |
|---|---|
| Manages the cluster | Runs application workloads |
| Contains API Server | Contains Kubelet |
| Contains etcd | Contains Container Runtime |
| Contains Scheduler | Commonly contains Kube-proxy |
| Contains Controller Manager | Runs application Pods |
| Makes scheduling decisions | Executes assigned workloads |

## 12. Interview Questions

**Q1. What is a Worker Node?**

A Worker Node is a physical or virtual machine in a Kubernetes cluster that runs application workloads inside Pods.

**Q2. What are the main Worker Node components?**

Kubelet, Kube-proxy, and Container Runtime.

**Q3. What is Kubelet?**

Kubelet is an agent that ensures Pods assigned to its node are running as expected.

**Q4. What is Kube-proxy?**

Kube-proxy implements Kubernetes Service networking using network rules.

**Q5. What is a Container Runtime?**

It is the software responsible for downloading images and creating and running containers.

**Q6. Can a Worker Node run multiple Pods?**

Yes. A Worker Node can run multiple Pods depending on available resources and scheduling constraints.

**Q7. What happens if a Worker Node fails?**

The Control Plane detects the node's unhealthy status. Workload controllers can create replacement Pods on healthy nodes when the required conditions are met.

**Q8. What is the difference between Kubelet and Scheduler?**

The Scheduler selects a suitable node for a Pod, while Kubelet ensures the assigned Pod runs on that node.

**Q9. How do you check Worker Node status?**

```bash
kubectl get nodes
```

**Q10. How do you troubleshoot a NotReady node?**

Use `kubectl describe node`, inspect node conditions and events, and check Kubelet and container runtime status and logs.

## 13. Summary

Worker Nodes are responsible for running containerized applications in Kubernetes.

Important components:

- Kubelet: Manages assigned Pod execution.
- Kube-proxy: Implements Service networking when deployed.
- Container Runtime: Runs containers.
- Pods: Run application containers.

Understanding Worker Nodes is essential for Kubernetes administration, application deployment, and troubleshooting.

---