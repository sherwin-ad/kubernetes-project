# Kubernetes Objects Laboratory

This hands-on lab introduces common Kubernetes objects and shows how they work together. You will inspect nodes, create Pods and a multi-container Pod, use labels and selectors, run a Job, compare a legacy ReplicationController with a ReplicaSet, and manage an application with a Deployment.

The exercises run in a dedicated `objects-lab` Namespace. Run commands in Windows PowerShell with a working `kubectl` context.

## Learning goals

- Understand container images, containers, and Pods
- Inspect cluster nodes and use Namespaces to organize objects
- Use `kubectl exec` to run a command inside a container
- Apply labels and select matching objects
- Run a finite task with a Job
- Compare ReplicationControllers, ReplicaSets, and Deployments

## Prerequisites

Check that the cluster is reachable and inspect its nodes:

```powershell
kubectl cluster-info
kubectl get nodes -o wide
```

A **node** is a machine in the cluster where Pods run. A **container image** is the packaged filesystem and metadata used to start a container. Kubernetes schedules containers inside **Pods**, its smallest deployable units. A Pod may contain one or more related containers that share network identity and can share mounted volumes.

## 1. Create an isolated Namespace

```powershell
kubectl create namespace objects-lab
kubectl get namespace objects-lab
```

A Namespace groups namespaced objects and helps separate this exercise from other workloads in the cluster. The examples specify `-n objects-lab` explicitly.

## 2. Create and inspect a Pod

Create a Pod using the NGINX image:

```powershell
kubectl run object-nginx -n objects-lab `
  --image=nginx:1.27 --labels="app=object-nginx,tier=frontend" --port=80
kubectl wait -n objects-lab --for=condition=Ready pod/object-nginx --timeout=120s
```

Inspect the Pod, its assigned node, labels, and image:

```powershell
kubectl get pod object-nginx -n objects-lab -o wide --show-labels
kubectl describe pod object-nginx -n objects-lab
```

The `kubectl describe` output includes the container image, events, and current status. Pods are replaceable objects: do not rely on a Pod IP staying the same after a Pod is recreated.

### Run commands inside a container

Use `kubectl exec` to run a command in the Pod's container:

```powershell
kubectl exec -n objects-lab object-nginx -- nginx -v
kubectl exec -n objects-lab object-nginx -- printenv HOSTNAME
```

For an interactive shell, if the image includes one:

```powershell
kubectl exec -it -n objects-lab object-nginx -- /bin/sh
```

Exit with `exit`. For a multi-container Pod, add `-c <container-name>` to choose which container receives the command.

## 3. Use labels and selectors

Labels are key-value metadata used to organize and select objects. Select the Pod by its `app` label:

```powershell
kubectl get pods -n objects-lab -l app=object-nginx
kubectl get pods -n objects-lab -l tier=frontend
kubectl get pods -n objects-lab -l app=object-nginx,tier=frontend
```

Add a label to the Pod and verify the selection:

```powershell
kubectl label pod object-nginx -n objects-lab environment=lab
kubectl get pod object-nginx -n objects-lab --show-labels
kubectl get pods -n objects-lab -l environment=lab
```

Remove the label when finished:

```powershell
kubectl label pod object-nginx -n objects-lab environment-
```

A **selector** matches labels. Controllers use selectors to identify the Pods they manage, and Services use selectors to find Pods to which they should route traffic.

## 4. Create a multi-container Pod

Containers in the same Pod can cooperate and share a volume. Create `multi-container-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-files
  namespace: objects-lab
  labels:
    app: shared-files
spec:
  containers:
    - name: writer
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          while true; do
            date > /shared/current-time.txt
            sleep 5
          done
      volumeMounts:
        - name: shared-data
          mountPath: /shared
    - name: reader
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          while true; do
            cat /shared/current-time.txt 2>/dev/null || true
            sleep 10
          done
      volumeMounts:
        - name: shared-data
          mountPath: /shared
          readOnly: true
  volumes:
    - name: shared-data
      emptyDir: {}
```

Apply the Pod and wait for both containers to be ready:

```powershell
kubectl apply -f multi-container-pod.yaml
kubectl wait -n objects-lab --for=condition=Ready pod/shared-files --timeout=120s
kubectl get pod shared-files -n objects-lab
```

Read the file from the `reader` container:

```powershell
kubectl exec -n objects-lab shared-files -c reader -- cat /shared/current-time.txt
```

The containers have separate processes but share the Pod's network identity and the `emptyDir` volume. The volume lasts for the lifetime of the Pod; it is not persistent storage and is removed when the Pod is deleted.

## 5. Run a Job

A **Job** creates one or more Pods to perform a finite task and tracks successful completion. Create `hello-job.yaml`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hello-job
  namespace: objects-lab
  labels:
    app: hello-job
spec:
  completions: 1
  parallelism: 1
  template:
    metadata:
      labels:
        app: hello-job
    spec:
      restartPolicy: Never
      containers:
        - name: hello
          image: busybox:1.36
          command:
            - sh
            - -c
            - echo "Job completed successfully"
```

Apply the Job and wait for it to complete:

```powershell
kubectl apply -f hello-job.yaml
kubectl wait -n objects-lab --for=condition=Complete job/hello-job --timeout=120s
kubectl get jobs,pods -n objects-lab -l app=hello-job
```

Read the Job Pod's output:

```powershell
kubectl logs -n objects-lab -l app=hello-job
```

Unlike a Deployment, a Job is intended to finish work rather than keep a long-running application available.

## 6. Observe a legacy ReplicationController

A **ReplicationController** maintains a desired number of matching Pods. It is a legacy controller; use a Deployment for new application workloads. This exercise is included to recognize older manifests and understand the historical comparison with ReplicaSets.

Create `replication-controller.yaml`:

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: legacy-web
  namespace: objects-lab
spec:
  replicas: 2
  selector:
    app: legacy-web
  template:
    metadata:
      labels:
        app: legacy-web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Apply it and observe the controller and Pods:

```powershell
kubectl apply -f replication-controller.yaml
kubectl get replicationcontrollers,pods -n objects-lab -l app=legacy-web
```

The ReplicationController maintains two matching Pods. It provides basic replication but lacks the richer selector features and rollout management provided by newer workload controllers.

## 7. Compare with a ReplicaSet

A **ReplicaSet** also maintains a desired number of matching Pods. Unlike a ReplicationController, its selector supports set-based expressions such as `In`, `NotIn`, and `Exists`. In normal application workflows, create a Deployment rather than managing a ReplicaSet directly.

Create `replicaset.yaml`:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web-rs
  namespace: objects-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web-rs
    matchExpressions:
      - key: tier
        operator: In
        values:
          - frontend
  template:
    metadata:
      labels:
        app: web-rs
        tier: frontend
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Apply and inspect the ReplicaSet:

```powershell
kubectl apply -f replicaset.yaml
kubectl get replicaset web-rs -n objects-lab
kubectl get pods -n objects-lab -l app=web-rs,tier=frontend
```

The selector's `matchLabels` and `matchExpressions` are combined: a Pod must satisfy both to be managed by this ReplicaSet.

## 8. Manage replicas and updates with a Deployment

A **Deployment** manages ReplicaSets and adds declarative updates and rollbacks. Create a Deployment:

```powershell
kubectl create deployment managed-web -n objects-lab `
  --image=nginx:1.27 --replicas=2
kubectl rollout status deployment/managed-web -n objects-lab
```

Inspect the Deployment, its ReplicaSet, and its Pods:

```powershell
kubectl get deployment,replicaset,pods -n objects-lab -l app=managed-web
kubectl describe deployment managed-web -n objects-lab
```

Scale it to three replicas:

```powershell
kubectl scale deployment/managed-web -n objects-lab --replicas=3
kubectl get pods -n objects-lab -l app=managed-web
```

Update the container image and wait for the rollout:

```powershell
kubectl set image deployment/managed-web -n objects-lab nginx=nginx:1.28
kubectl rollout status deployment/managed-web -n objects-lab
kubectl rollout history deployment/managed-web -n objects-lab
```

Roll back to the previous revision:

```powershell
kubectl rollout undo deployment/managed-web -n objects-lab
kubectl rollout status deployment/managed-web -n objects-lab
kubectl get deployment managed-web -n objects-lab `
  -o jsonpath="{.spec.template.spec.containers[0].image}"
```

The Deployment updates Pods gradually and retains revision history. The `rollout undo` command reverts the Deployment's Pod template to the prior revision.

## 9. Clean up

Inspect the objects created in this Namespace:

```powershell
kubectl get all -n objects-lab
```

Delete the Namespace to remove all lab objects and their Pods:

```powershell
kubectl delete namespace objects-lab
```

Remove the manifest files created in the repository directory:

```powershell
Remove-Item multi-container-pod.yaml, hello-job.yaml, replication-controller.yaml, replicaset.yaml -ErrorAction SilentlyContinue
```

## Key takeaways

- Containers run inside Pods; a Pod may contain multiple cooperating containers.
- Images provide the packaged application and runtime filesystem for containers.
- Nodes provide capacity for Pods, while Namespaces organize namespaced resources.
- Labels and selectors connect Pods to controllers and Services.
- Jobs track finite tasks; ReplicationControllers, ReplicaSets, and Deployments maintain long-running replicas at different levels of capability.
- Deployments are the recommended way to manage application replicas and rolling updates.

## References

- [Concept of Containers](https://www.geeksforgeeks.org/cloud-computing/kubernetes-concept-of-containers/)
- [Introduction to Container Orchestration](https://www.geeksforgeeks.org/devops/introduction-to-kubernetes-k8s/)
- [Images](https://www.geeksforgeeks.org/devops/kubernetes-images/)
- [Jobs](https://www.geeksforgeeks.org/devops/kubernetes-jobs/)
- [Labels & Selectors](https://www.geeksforgeeks.org/devops/kubernetes-labels-selectors/)
- [Pod](https://www.geeksforgeeks.org/devops/kubernetes-pods/)
- [Namespace](https://www.geeksforgeeks.org/devops/kubernetes-namespaces/)
- [Node](https://www.geeksforgeeks.org/devops/kubernetes-node/)
- [Run a Command in Pod's Containers](https://www.geeksforgeeks.org/devops/kubernetes-run-a-command-in-pods-containers/)
- [Create Multiple Container in a Pod](https://www.geeksforgeeks.org/devops/kubernetes-creating-multiple-container-in-a-pod/)
- [Replication Controller](https://www.geeksforgeeks.org/devops/kubernetes-replication-controller/)
- [Difference Between Replicaset and Replication Controller](https://www.geeksforgeeks.org/devops/kuberneters-difference-between-replicaset-and-replication-controller/)
- [Deployments](https://www.geeksforgeeks.org/devops/kubernetes-deployment/)
- [Replicaset](https://www.geeksforgeeks.org/devops/kubernetes-creating-a-replicaset/)
