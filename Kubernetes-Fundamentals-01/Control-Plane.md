# Kubernetes Control Plane

## 1. Introduction

The Control Plane is the brain of a Kubernetes cluster.

It manages the overall cluster and makes decisions about application deployment, scheduling, scaling, and resource management.

The Control Plane ensures that the actual cluster state matches the desired state defined by the user.

For example:

If you create a Deployment with three replicas, the Control Plane works to ensure that three application Pods are running.

## 2. Control Plane Architecture

The Control Plane consists of the following components:

1. API Server
2. etcd
3. Scheduler
4. Controller Manager
5. Cloud Controller Manager (when applicable)

### Architecture Diagram

```text
                 CONTROL PLANE
                       |
          +------------+------------+
          |            |            |
      API Server     Scheduler   Controller
          |                       Manager
          |
         etcd
          |
    Cluster State
```

## 3. API Server (kube-apiserver)

The API Server is the central communication interface of Kubernetes.

All Kubernetes API requests are processed through the API Server.

### Responsibilities

- Receives requests from kubectl.
- Authenticates users.
- Authorizes requests.
- Validates resource configurations.
- Processes API operations.
- Communicates with etcd.
- Provides API access to Kubernetes components.

### Example

Create an Nginx Deployment:

```bash
kubectl create deployment nginx --image=nginx
```

In this process:

1. kubectl sends a request to the API Server.
2. API Server authenticates and authorizes the request.
3. The request is validated.
4. The API Server stores the updated cluster state in etcd.
5. Controllers observe the new Deployment and work to create the required ReplicaSet and Pods.

## 4. etcd

etcd is a distributed key-value database used by Kubernetes.

It stores the cluster's persistent data.

### Responsibilities

- Stores cluster configuration.
- Stores Kubernetes resource information.
- Stores desired state.
- Stores current cluster state information.
- Supports consistent and reliable data storage.

### Important Points

- etcd is a critical Control Plane component.
- It stores Kubernetes cluster data.
- It uses the Raft consensus algorithm.
- Regular backups are important.
- Only the API Server should normally access etcd directly.

### Check etcd Pod

On a kubeadm-based cluster, run:

```bash
kubectl get pods -n kube-system
```

Look for the etcd Pod if etcd is deployed as a static Pod.

## 5. Scheduler (kube-scheduler)

The Scheduler selects a suitable Worker Node for newly created Pods that do not have a node assigned.

### Responsibilities

- Watches for unscheduled Pods.
- Checks available node resources.
- Considers scheduling constraints.
- Selects a suitable node.
- Assigns the Pod to the selected node through the API Server.

### Example

Suppose your cluster has three Worker Nodes:

| Worker Node | Available CPU | Available Memory |
|---|---:|---:|
| Node 1 | 1 CPU | 2 GB |
| Node 2 | 4 CPU | 8 GB |
| Node 3 | 2 CPU | 4 GB |

Suppose a Pod requires 2 CPU and 4 GB memory.

The Scheduler evaluates the resource requests and other scheduling requirements before selecting a suitable node.

### Important Scheduling Factors

- CPU requests.
- Memory requests.
- Node selectors.
- Node affinity.
- Taints and tolerations.
- Pod affinity and anti-affinity.
- Available node resources.

## 6. Controller Manager (kube-controller-manager)

The Controller Manager runs controllers that continuously monitor Kubernetes resources.

Controllers work to maintain the desired state.

### Responsibilities

- Monitors cluster resources.
- Detects differences between desired and current state.
- Takes corrective actions.
- Maintains application replicas.
- Manages different Kubernetes resources.

### Example

Suppose you create a Deployment with three replicas.

```bash
kubectl create deployment nginx --image=nginx --replicas=3
```

Check the Pods:

```bash
kubectl get pods
```

If one Pod is deleted, the Deployment's ReplicaSet controller works to create a replacement Pod.

### Important Controllers

- Node Controller.
- ReplicaSet Controller.
- Job Controller.
- Namespace Controller.
- Service Account Controller.
- EndpointSlice Controller.

## 7. Cloud Controller Manager

Cloud Controller Manager integrates Kubernetes with supported cloud provider services.

It is mainly used in cloud-based Kubernetes environments.

### Responsibilities

- Cloud node integration.
- Cloud load balancer integration.
- Cloud networking integration.
- Cloud infrastructure management.

### Example

In Amazon EKS, Kubernetes can integrate with AWS services using supported cloud integrations and controllers.

Examples include:

- AWS Load Balancer Controller.
- Cloud-specific storage integrations.
- Cloud networking integrations.

## 8. How Control Plane Works Together

Let's understand the complete workflow.

Suppose you want to deploy an Nginx application.

### Step 1: Submit a Request

```bash
kubectl create deployment nginx --image=nginx --replicas=2
```

### Step 2: API Server

The API Server receives and validates the request.

### Step 3: etcd

The API Server persists the updated cluster state in etcd.

### Step 4: Controller Manager

The Deployment controller creates a ReplicaSet, which works to maintain two Pods.

### Step 5: Scheduler

The Scheduler selects suitable Worker Nodes for the unscheduled Pods.

### Step 6: Worker Node

The Kubelet on each selected node works with the container runtime to start the assigned Pods.

### Step 7: Desired State

Kubernetes continuously monitors the resources and works to maintain the desired state.

## 9. Control Plane vs Worker Node

| Control Plane | Worker Node |
|---|---|
| Manages the cluster | Runs application workloads |
| Contains API Server | Contains Kubelet |
| Contains etcd | Contains Container Runtime |
| Contains Scheduler | Runs Pods |
| Contains Controller Manager | Commonly runs Kube-proxy |
| Makes scheduling decisions | Executes assigned workloads |

## 10. Control Plane Troubleshooting

A Kubernetes administrator should understand basic Control Plane troubleshooting.

### Problem 1: API Server Not Responding

Check cluster information:

```bash
kubectl cluster-info
```

Check system Pods:

```bash
kubectl get pods -n kube-system
```

Possible causes:

- API Server process is unavailable.
- Network connectivity issues.
- Certificate problems.
- Control Plane resource exhaustion.

### Problem 2: Scheduler Not Working

Check system Pods:

```bash
kubectl get pods -n kube-system
```

Check unscheduled Pods:

```bash
kubectl get pods -A -o wide
```

Describe a Pod:

```bash
kubectl describe pod <pod-name>
```

Look for events such as:

```text
FailedScheduling
```

Possible causes:

- Insufficient CPU.
- Insufficient memory.
- Node selector mismatch.
- Untolerated taints.
- Scheduling constraints.

### Problem 3: Controller Manager Issues

Check system Pods:

```bash
kubectl get pods -n kube-system
```

Check Deployment status:

```bash
kubectl get deployments -A
```

Check ReplicaSets:

```bash
kubectl get replicasets -A
```

### Problem 4: etcd Issues

Check system Pods:

```bash
kubectl get pods -n kube-system
```

On kubeadm clusters, inspect etcd logs:

```bash
kubectl logs -n kube-system <etcd-pod-name>
```

Possible causes:

- Storage problems.
- Disk space exhaustion.
- Network connectivity issues.
- etcd quorum problems.

**Note:** Control Plane troubleshooting access depends on whether you use a self-managed or managed Kubernetes service. In Amazon EKS, the AWS-managed Control Plane components are not directly accessible as ordinary Pods.

## 11. Important Kubernetes Commands

Check cluster information:

```bash
kubectl cluster-info
```

Check nodes:

```bash
kubectl get nodes
```

Check system Pods:

```bash
kubectl get pods -n kube-system
```

Check cluster events:

```bash
kubectl get events -A
```

Check API resources:

```bash
kubectl api-resources
```

Check API versions:

```bash
kubectl api-versions
```

Check detailed cluster information:

```bash
kubectl describe nodes
```

## 12. Interview Questions

**Q1. What is the Kubernetes Control Plane?**

The Control Plane is responsible for managing the Kubernetes cluster, scheduling workloads, maintaining the desired state, and managing cluster resources.

**Q2. What are the main Control Plane components?**

API Server, etcd, Scheduler, Controller Manager, and Cloud Controller Manager.

**Q3. What is the role of API Server?**

It acts as the central communication interface and processes Kubernetes API requests.

**Q4. What is etcd?**

etcd is a distributed key-value store used to persist Kubernetes cluster data.

**Q5. What is the role of Scheduler?**

The Scheduler selects suitable Worker Nodes for unscheduled Pods.

**Q6. What is the role of Controller Manager?**

It runs controllers that monitor resources and help maintain the desired cluster state.

**Q7. What happens if etcd fails?**

The Kubernetes API Server may be unable to read or persist cluster state correctly. This can severely affect cluster management operations.

**Q8. What happens if the Scheduler fails?**

New Pods that require scheduling may remain in the Pending state because no node is selected for them. Already-running Pods can continue running.

**Q9. Can Kubernetes work if the Control Plane becomes unavailable?**

Already-running workloads may continue running, depending on the failure. However, cluster management and new scheduling operations can be affected.

**Q10. What is the difference between API Server and Controller Manager?**

The API Server processes Kubernetes API requests, while the Controller Manager runs controllers that maintain the desired state.

## 13. Summary

The Control Plane is the management layer of Kubernetes.

Its major components are:

- API Server: Handles API requests.
- etcd: Stores cluster data.
- Scheduler: Selects nodes for Pods.
- Controller Manager: Maintains desired state.
- Cloud Controller Manager: Integrates cloud services.

Understanding the Control Plane is essential for Kubernetes administration and troubleshooting.

---