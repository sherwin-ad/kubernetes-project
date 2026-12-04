# Kubernetes Scheduling Laboratory

This lab demonstrates how Kubernetes chooses a node for a Pod and how you can influence that choice with node labels, `nodeSelector`, node affinity, taints, tolerations, and manual assignment.

The exercises use a dedicated three-node Kind cluster so that there are separate worker nodes to schedule onto. Run the commands in Windows PowerShell from the repository directory. The cluster configuration is provided in [kind-cluster.yaml](./kind-cluster.yaml).

## Learning goals

- Observe the default scheduler placing Pods on nodes
- Require a node label with `nodeSelector`
- Use required and preferred node affinity
- Use taints to repel Pods and tolerations to allow placement
- Understand that `nodeName` bypasses normal scheduling

## 1. Create a dedicated Kind cluster

Create a cluster named `scheduling-lab`:

```powershell
kind create cluster --name scheduling-lab --config kind-cluster.yaml
kubectl cluster-info --context kind-scheduling-lab
kubectl get nodes --context kind-scheduling-lab -o wide
```

Wait until all three nodes show `Ready`. Expected node names are:

```text
scheduling-lab-control-plane
scheduling-lab-worker
scheduling-lab-worker2
```

For every command below, select this cluster's context:

```powershell
kubectl config use-context kind-scheduling-lab
kubectl config current-context
```

This lab creates a separate cluster rather than changing taints or labels on your existing Minikube or Kind cluster.

## 2. Create an isolated Namespace and inspect nodes

```powershell
kubectl create namespace scheduling-lab
kubectl get nodes --show-labels
```

A **scheduler** watches for Pods that do not yet have a node assignment and selects a suitable node. It considers Pod requirements, node labels, taints and tolerations, available resources, and other constraints. The selected node's kubelet then starts the Pod's containers.

## 3. Schedule a Pod using a node label

Add a custom label to the first worker:

```powershell
kubectl label node scheduling-lab-worker workload=web --overwrite
kubectl get node scheduling-lab-worker --show-labels
```

Create `node-selector-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-selector-nginx
  namespace: scheduling-lab
spec:
  nodeSelector:
    workload: web
  containers:
    - name: nginx
      image: nginx:1.27
```

Apply the Pod and verify its assigned node:

```powershell
kubectl apply -f node-selector-pod.yaml
kubectl wait -n scheduling-lab --for=condition=Ready pod/node-selector-nginx --timeout=120s
kubectl get pod node-selector-nginx -n scheduling-lab -o wide
```

The `NODE` column should show `scheduling-lab-worker`. `nodeSelector` is a hard requirement: every selected node must have all the requested label key-value pairs.

Observe what happens when the required label is absent. Delete and recreate the Pod after removing the label:

```powershell
kubectl delete pod node-selector-nginx -n scheduling-lab
kubectl label node scheduling-lab-worker workload-
kubectl apply -f node-selector-pod.yaml
kubectl get pod node-selector-nginx -n scheduling-lab -o wide
kubectl describe pod node-selector-nginx -n scheduling-lab
```

The Pod should remain `Pending`; the `Events` section should report that no node matches the selector. Restore the label and wait for scheduling:

```powershell
kubectl label node scheduling-lab-worker workload=web --overwrite
kubectl wait -n scheduling-lab --for=condition=Ready pod/node-selector-nginx --timeout=120s
kubectl get pod node-selector-nginx -n scheduling-lab -o wide
```

## 4. Use node affinity

Node affinity expresses richer placement rules than `nodeSelector`. Label the second worker:

```powershell
kubectl label node scheduling-lab-worker2 workload=batch --overwrite
```

Create `node-affinity-pod.yaml` with a required affinity rule:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: required-affinity-nginx
  namespace: scheduling-lab
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: workload
                operator: In
                values:
                  - batch
  containers:
    - name: nginx
      image: nginx:1.27
```

Apply it and check the placement:

```powershell
kubectl apply -f node-affinity-pod.yaml
kubectl wait -n scheduling-lab --for=condition=Ready pod/required-affinity-nginx --timeout=120s
kubectl get pod required-affinity-nginx -n scheduling-lab -o wide
```

It should run on `scheduling-lab-worker2`. `requiredDuringSchedulingIgnoredDuringExecution` is a hard rule during scheduling. If the node's label is later removed, Kubernetes does not automatically evict this already-running Pod; `IgnoredDuringExecution` describes that behavior.

A preference is a soft rule. Create `preferred-affinity-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: preferred-affinity-nginx
  namespace: scheduling-lab
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 1
          preference:
            matchExpressions:
              - key: workload
                operator: In
                values:
                  - batch
  containers:
    - name: nginx
      image: nginx:1.27
```

Apply and observe the node chosen:

```powershell
kubectl apply -f preferred-affinity-pod.yaml
kubectl wait -n scheduling-lab --for=condition=Ready pod/preferred-affinity-nginx --timeout=120s
kubectl get pod preferred-affinity-nginx -n scheduling-lab -o wide
```

The scheduler prefers `scheduling-lab-worker2`, but can select another eligible node if constraints or available capacity make that a better fit. A preference does not guarantee placement.

## 5. Repel Pods with a taint and allow a tolerating Pod

Taints repel Pods from a node unless a Pod has a matching toleration. Add a test taint to the first worker:

```powershell
kubectl taint node scheduling-lab-worker scheduling-test=true:NoSchedule --overwrite
kubectl describe node scheduling-lab-worker | Select-String -Pattern "Taints"
```

Create `no-toleration-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-toleration
  namespace: scheduling-lab
spec:
  nodeSelector:
    workload: web
  containers:
    - name: nginx
      image: nginx:1.27
```

Create `toleration-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: with-toleration
  namespace: scheduling-lab
spec:
  nodeSelector:
    workload: web
  tolerations:
    - key: scheduling-test
      operator: Equal
      value: "true"
      effect: NoSchedule
  containers:
    - name: nginx
      image: nginx:1.27
```

Apply both Pods and compare their status:

```powershell
kubectl apply -f no-toleration-pod.yaml
kubectl apply -f toleration-pod.yaml
kubectl get pods -n scheduling-lab -o wide
kubectl describe pod no-toleration -n scheduling-lab
kubectl describe pod with-toleration -n scheduling-lab
```

The `no-toleration` Pod should remain `Pending` because its node selector requires the tainted worker but it does not tolerate the taint. The `with-toleration` Pod should run on that worker. The toleration permits placement on the tainted node; by itself, it does not require the scheduler to choose that node. Here, `nodeSelector` provides the placement requirement.

Taint effects:

- `NoSchedule`: new Pods without a matching toleration are not scheduled on the node.
- `PreferNoSchedule`: the scheduler tries to avoid the node, but may use it.
- `NoExecute`: Pods without a matching toleration are not scheduled there and existing Pods may be evicted.

Remove the test taint after observing the result:

```powershell
kubectl taint node scheduling-lab-worker scheduling-test=true:NoSchedule-
```

## 6. Assign a Pod manually with `nodeName`

Create `manual-scheduling-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: manually-assigned-nginx
  namespace: scheduling-lab
spec:
  nodeName: scheduling-lab-worker2
  containers:
    - name: nginx
      image: nginx:1.27
```

Apply and inspect the assignment:

```powershell
kubectl apply -f manual-scheduling-pod.yaml
kubectl wait -n scheduling-lab --for=condition=Ready pod/manually-assigned-nginx --timeout=120s
kubectl get pod manually-assigned-nginx -n scheduling-lab -o wide
```

The Pod is assigned directly to `scheduling-lab-worker2`. `nodeName` bypasses the scheduler; Kubernetes does not perform normal scheduler filtering and placement for this Pod. Use it only when direct assignment is specifically needed, not as the usual way to select nodes.

## 7. Clean up

Remove the test taint and labels before removing the lab resources:

```powershell
kubectl taint node scheduling-lab-worker scheduling-test=true:NoSchedule-
kubectl label node scheduling-lab-worker workload-
kubectl label node scheduling-lab-worker2 workload-
```

Delete the lab Namespace:

```powershell
kubectl delete namespace scheduling-lab
```

Remove the manifest files created in the repository directory:

```powershell
Remove-Item node-selector-pod.yaml, node-affinity-pod.yaml, preferred-affinity-pod.yaml, no-toleration-pod.yaml, toleration-pod.yaml, manual-scheduling-pod.yaml -ErrorAction SilentlyContinue
```

If you created the dedicated cluster only for this lab, delete it after confirming that you no longer need its resources:

```powershell
kind delete cluster --name scheduling-lab
```

## Key takeaways

- The default scheduler assigns eligible, unscheduled Pods to nodes.
- `nodeSelector` and required affinity impose hard placement constraints.
- Preferred affinity influences placement but is not guaranteed.
- Taints repel Pods; tolerations permit matching taints but do not attract Pods.
- `nodeName` sets the node directly and bypasses normal scheduler placement.
- Always remove test taints and labels during cleanup.

## References

- [Manual Scheduling](https://www.geeksforgeeks.org/devops/manual-scheduling-in-kubernetes/)
- [Taints And Tolerations](https://www.geeksforgeeks.org/devops/how-to-use-kubernetes-taints-and-tolerations/)
- [Node Affinity](https://www.geeksforgeeks.org/devops/node-affinity-in-kubernetes/)
