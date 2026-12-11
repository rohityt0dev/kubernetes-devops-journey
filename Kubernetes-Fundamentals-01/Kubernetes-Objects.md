# Kubernetes Objects

## 1. Introduction

Kubernetes Objects are persistent entities used to represent the desired state of a Kubernetes cluster.

They define how applications should run and how Kubernetes resources should be managed.

For example, Kubernetes Objects can define:

- Which container image should run.
- How many Pod replicas are required.
- Which ports should be exposed.
- How applications should communicate.
- How application configuration should be stored.
- How storage should be attached.

Kubernetes continuously works to maintain the desired state defined by these objects.

## 2. What is a Kubernetes Object?

A Kubernetes Object represents a resource in the Kubernetes cluster.

Examples:

- Pod
- Deployment
- ReplicaSet
- Service
- Namespace
- ConfigMap
- Secret
- PersistentVolume
- PersistentVolumeClaim
- DaemonSet
- StatefulSet
- Job
- CronJob

Most Kubernetes Objects can be created and managed using YAML configuration files.

## 3. Kubernetes Object YAML Structure

A typical Kubernetes YAML manifest contains four main sections:

1. apiVersion
2. kind
3. metadata
4. spec

### Example YAML

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod

spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

### Explanation

| Field | Description |
|---|---|
| apiVersion | Kubernetes API version |
| kind | Type of Kubernetes Object |
| metadata | Object name, labels, and annotations |
| spec | Desired configuration of the object |

## 4. Important Kubernetes Objects

### 4.1 Pod

A Pod is the smallest deployable unit in Kubernetes.

It contains one or more containers that share network resources and can share storage volumes.

**Example:**

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod

spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

Create Pod:

```bash
kubectl apply -f pod.yaml
```

Check Pods:

```bash
kubectl get pods
```

Delete Pod:

```bash
kubectl delete -f pod.yaml
```

### 4.2 Deployment

A Deployment manages application Pods using ReplicaSets.

It provides:

- Application deployment.
- Replica management.
- Rolling updates.
- Rollbacks.
- Desired-state management.

**Example:**

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

Create Deployment:

```bash
kubectl apply -f deployment.yaml
```

Check Deployment:

```bash
kubectl get deployments
```

Check Pods:

```bash
kubectl get pods
```

Scale Deployment:

```bash
kubectl scale deployment nginx-deployment --replicas=5
```

### 4.3 ReplicaSet

A ReplicaSet maintains a specified number of identical Pod replicas.

For example, if three replicas are required, the ReplicaSet works to maintain three matching Pods.

**Example:**

```yaml
apiVersion: apps/v1
kind: ReplicaSet

metadata:
  name: nginx-replicaset

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
```

Check ReplicaSets:

```bash
kubectl get replicasets
```

**Important:** In normal application deployments, we use Deployments instead of creating ReplicaSets directly.

### 4.4 Service

A Service provides a stable network endpoint to access a group of Pods.

Pod IP addresses can change when Pods are replaced. A Service provides a stable way to reach the application.

Common Service types:

| Service Type | Description |
|---|---|
| ClusterIP | Exposes an application inside the cluster |
| NodePort | Exposes an application through a port on cluster nodes |
| LoadBalancer | Exposes an application through an external load balancer when supported |

**Example:**

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-service

spec:
  type: ClusterIP

  selector:
    app: nginx

  ports:
    - port: 80
      targetPort: 80
```

Create Service:

```bash
kubectl apply -f service.yaml
```

Check Services:

```bash
kubectl get services
```

### 4.5 Namespace

A Namespace provides logical separation of resources inside a Kubernetes cluster.

It helps organize resources for different teams, applications, and environments.

Common examples:

- Development
- Testing
- Production

Create Namespace:

```bash
kubectl create namespace dev
```

Example YAML:

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: development
```

Check Namespaces:

```bash
kubectl get namespaces
```

Deploy an application inside a Namespace:

```bash
kubectl create deployment nginx --image=nginx -n dev
```

### 4.6 ConfigMap

A ConfigMap stores non-sensitive application configuration data.

It separates application configuration from container images.

Examples:

- Application environment.
- Database hostname.
- Application settings.
- Configuration files.

**Example:**

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: app-config

data:
  APP_ENV: production
  APP_PORT: "8080"
```

Create ConfigMap:

```bash
kubectl apply -f configmap.yaml
```

Check ConfigMaps:

```bash
kubectl get configmaps
```

### 4.7 Secret

A Secret stores sensitive configuration data such as passwords, tokens, and credentials.

**Example:**

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: app-secret

type: Opaque

stringData:
  username: admin
  password: change-me
```

Create Secret:

```bash
kubectl apply -f secret.yaml
```

Check Secrets:

```bash
kubectl get secrets
```

**Important Security Note:**

Kubernetes Secret data is base64-encoded, not automatically encrypted just because it is stored as a Secret.

For production environments:

- Enable encryption at rest.
- Apply least-privilege RBAC.
- Avoid committing real credentials to GitHub.
- Consider an external secret-management solution.

### 4.8 PersistentVolume (PV)

A PersistentVolume is a storage resource available to a Kubernetes cluster.

It provides storage independently of the lifecycle of an individual Pod.

**Example:**

```yaml
apiVersion: v1
kind: PersistentVolume

metadata:
  name: local-pv

spec:
  capacity:
    storage: 1Gi

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  storageClassName: manual

  hostPath:
    path: /mnt/data
```

Check PersistentVolumes:

```bash
kubectl get pv
```

**Note:** This local `hostPath` example is intended for learning. Production storage should generally use an appropriate persistent storage backend.

### 4.9 PersistentVolumeClaim (PVC)

A PersistentVolumeClaim is a request for storage by an application.

A PVC allows a Pod to request storage without needing to manage the underlying storage details directly.

**Example:**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: app-pvc

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 1Gi

  storageClassName: manual
```

Check PVC:

```bash
kubectl get pvc
```

### 4.10 DaemonSet

A DaemonSet ensures that a copy of a Pod runs on each eligible node.

Common use cases:

- Log collection.
- Monitoring agents.
- Node-level networking agents.
- Security agents.

**Example:**

```yaml
apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: nginx-daemonset

spec:
  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
```

Check DaemonSets:

```bash
kubectl get daemonsets
```

### 4.11 StatefulSet

A StatefulSet manages applications that require stable identities and persistent storage.

Common use cases:

- Databases.
- Distributed systems.
- Stateful applications.

Important features:

- Stable Pod identities.
- Ordered deployment and scaling.
- Persistent storage association.
- Ordered termination and updates.

**Example:**

```yaml
apiVersion: apps/v1
kind: StatefulSet

metadata:
  name: nginx-statefulset

spec:
  serviceName: nginx-headless
  replicas: 2

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
```

Note: In a complete StatefulSet setup, create the corresponding headless Service named `nginx-headless`.

Check StatefulSets:

```bash
kubectl get statefulsets
```

### 4.12 Job

A Job creates Pods that run tasks until they complete successfully.

Common use cases:

- Database backups.
- Data processing.
- Batch jobs.
- One-time scripts.

**Example:**

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: hello-job

spec:
  template:
    spec:
      containers:
        - name: hello
          image: busybox:latest
          command:
            - "sh"
            - "-c"
            - "echo Hello Kubernetes"

      restartPolicy: Never
```

Check Jobs:

```bash
kubectl get jobs
```

### 4.13 CronJob

A CronJob creates Jobs on a scheduled basis.

It is similar to Linux cron scheduling.

Common use cases:

- Scheduled backups.
- Regular cleanup tasks.
- Automated reports.
- Periodic data processing.

**Example:**

```yaml
apiVersion: batch/v1
kind: CronJob

metadata:
  name: hello-cronjob

spec:
  schedule: "*/5 * * * *"

  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: hello
              image: busybox:latest
              command:
                - "sh"
                - "-c"
                - "echo Hello Kubernetes"

          restartPolicy: OnFailure
```

Check CronJobs:

```bash
kubectl get cronjobs
```

The example schedule runs every five minutes.

## 5. Kubernetes Objects Comparison

| Object | Main Purpose |
|---|---|
| Pod | Runs application containers |
| Deployment | Manages stateless application releases |
| ReplicaSet | Maintains Pod replicas |
| Service | Provides stable network access |
| Namespace | Organizes cluster resources |
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive configuration data |
| PersistentVolume | Represents storage resources |
| PersistentVolumeClaim | Requests storage |
| DaemonSet | Runs Pods on eligible nodes |
| StatefulSet | Manages stateful applications |
| Job | Runs tasks until completion |
| CronJob | Runs scheduled tasks |

## 6. Important Kubernetes Object Commands

Create or update resources:

```bash
kubectl apply -f file.yaml
```

Delete resources:

```bash
kubectl delete -f file.yaml
```

List Pods:

```bash
kubectl get pods
```

List Deployments:

```bash
kubectl get deployments
```

List Services:

```bash
kubectl get services
```

List all common resources:

```bash
kubectl get all
```

Get details of an object:

```bash
kubectl describe pod <pod-name>
```

View YAML configuration:

```bash
kubectl get deployment <deployment-name> -o yaml
```

View application logs:

```bash
kubectl logs <pod-name>
```

## 7. Practical Lab: Deploy Nginx Using Kubernetes Objects

### Step 1: Create a Deployment

Create a file named `deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

### Step 2: Apply the Deployment

```bash
kubectl apply -f deployment.yaml
```

### Step 3: Check Pods

```bash
kubectl get pods
```

### Step 4: Create a Service

Create a file named `service.yaml`.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-service

spec:
  type: NodePort

  selector:
    app: nginx

  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

### Step 5: Apply the Service

```bash
kubectl apply -f service.yaml
```

### Step 6: Check Services

```bash
kubectl get services
```

### Step 7: Access the Application

For a local cluster, you can use:

```bash
kubectl port-forward service/nginx-service 8080:80
```

Open:

```text
http://localhost:8080
```

You should see the Nginx welcome page.

### Step 8: Clean Up

```bash
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
```

## 8. Interview Questions

**Q1. What are Kubernetes Objects?**

Kubernetes Objects are persistent entities that represent the desired state of applications and resources in a Kubernetes cluster.

**Q2. What is the difference between Pod and Deployment?**

A Pod runs containers, while a Deployment manages Pods through ReplicaSets and provides scaling and update capabilities.

**Q3. What is a ReplicaSet?**

A ReplicaSet maintains the desired number of matching Pod replicas.

**Q4. What is a Kubernetes Service?**

A Service provides a stable network endpoint to access a group of Pods.

**Q5. What is the difference between ConfigMap and Secret?**

ConfigMap stores non-sensitive configuration data, while Secret stores sensitive configuration data.

**Q6. What is a Namespace?**

A Namespace provides logical separation and organization of Kubernetes resources.

**Q7. What is the difference between StatefulSet and Deployment?**

Deployment is commonly used for stateless applications, while StatefulSet manages applications requiring stable identities and persistent storage.

**Q8. What is a DaemonSet?**

A DaemonSet ensures that a copy of a Pod runs on every eligible node.

**Q9. What is the difference between PV and PVC?**

PV represents a storage resource, while PVC represents a request for storage.

**Q10. What is a CronJob?**

A CronJob creates Jobs on a scheduled basis.

**Q11. How do you create a Kubernetes object using YAML?**

Use the following command:

```bash
kubectl apply -f file.yaml
```

**Q12. What happens if a Pod managed by a Deployment is deleted?**

The ReplicaSet controller creates a replacement Pod to maintain the desired replica count.

## 9. Summary

Kubernetes Objects define how applications and resources should operate inside a cluster.

Important objects include:

- Pod
- Deployment
- ReplicaSet
- Service
- Namespace
- ConfigMap
- Secret
- PersistentVolume
- PersistentVolumeClaim
- DaemonSet
- StatefulSet
- Job
- CronJob

Understanding these objects is essential for deploying and managing applications in Kubernetes.

---