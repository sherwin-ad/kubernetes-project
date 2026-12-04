# Kubernetes Learning Path with Hands-On Labs

Since you're already using **Minikube**, **kubectl**, **Ingress**, and **Deployments**, here's a practical Kubernetes learning path with hands-on exercises after every topic.

# How This Tutorial Works

This learning path follows the same lifecycle as a real application:

1. Create a cluster.
2. Package the application as containers and run it in Pods.
3. Use ReplicaSets and Deployments for multiple copies and updates.
4. Expose the application with a Service or Ingress.
5. Supply configuration and credentials.
6. Add storage, health checks, and resource limits.
7. Monitor, troubleshoot, and clean up the resources.

Run the PowerShell examples from the repository directory. Commands beginning with `kubectl` communicate with the Kubernetes API; commands beginning with `minikube` manage the local cluster.

## What You Should Learn

- A **manifest** describes the desired state in YAML.
- Kubernetes continuously compares desired state with actual state.
- A **Pod** runs containers; a **Deployment** manages Pods; a **Service** provides network access.
- Labels connect Services and controllers to Pods.
- Kubernetes objects are normally created with `kubectl apply -f <file>`.
- `kubectl get`, `kubectl describe`, and `kubectl logs` are the first commands to use when troubleshooting.

## Before Starting

1. Install Docker or another supported container runtime.
2. Install [Minikube](https://minikube.sigs.k8s.io/docs/start/) and `kubectl`.
3. Confirm both tools are available:

```powershell
minikube version
kubectl version --client
```

4. Start the cluster:

```powershell
minikube start
kubectl cluster-info
kubectl get nodes
```

The node should change from `NotReady` to `Ready`. If it remains unavailable, check Docker and run:

```powershell
minikube status
minikube logs
```

## Core Troubleshooting Pattern

For a resource that is not working, run these commands in order:

```powershell
kubectl get <resource>
kubectl describe <resource> <name>
kubectl logs <pod-name>
kubectl get events --sort-by=.metadata.creationTimestamp
```

This reveals whether the object exists, why Kubernetes rejected or failed it, what the container printed, and the latest cluster events.

---

# Complete Step-by-Step Tutorial

## Step 1: Verify the cluster

```powershell
minikube start
kubectl cluster-info
kubectl get nodes
kubectl get namespaces
```

**Explanation:** The control plane manages cluster state. Minikube runs it and its worker node locally. `kubectl` sends commands to the Kubernetes API server.

Expected node output:

```text
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   ...   ...
```

Complete this step only after `kubectl get nodes` shows `Ready`.

## Step 2: Run and inspect a Pod

Create `pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
    - name: nginx
      image: nginx
```

Apply and inspect it:

```powershell
kubectl apply -f pod.yaml
kubectl get pods
kubectl describe pod nginx-pod
kubectl logs nginx-pod
```

**Explanation:** A Pod is the smallest deployable unit. Kubernetes assigns the Pod to a node and the kubelet starts the container. `describe` shows scheduling and container events, while `logs` shows application output.

Open an interactive shell and check the version:

```powershell
kubectl exec -it nginx-pod -- sh
nginx -v
exit
```

## Step 3: Create a ReplicaSet

Save the following as `replicaset.yaml`:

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
          image: nginx
```

Apply it and test self-healing:

```powershell
kubectl apply -f replicaset.yaml
kubectl get rs
kubectl get pods
kubectl delete pod <one-pod-name>
kubectl get pods -w
```

**Explanation:** `spec.replicas` is the desired Pod count. The selector identifies matching Pods, and the controller creates replacements when Pods disappear. Use a Deployment in normal application workflows because it also manages rollouts.

## Step 4: Deploy and update an application

```powershell
kubectl create deployment web --image=nginx:1.25
kubectl get deployments
kubectl get pods
kubectl scale deployment web --replicas=5
kubectl set image deployment/web nginx=nginx:1.26
kubectl rollout status deployment web
kubectl rollout history deployment web
```

**Explanation:** A Deployment creates and updates ReplicaSets for rolling releases. Increasing replicas adds Pods, changing the image starts a rollout, and Kubernetes gradually replaces old Pods.

Record and test a rollback:

```powershell
kubectl annotate deployment web kubernetes.io/change-cause="Upgrade nginx"
kubectl rollout undo deployment web
kubectl rollout status deployment web
kubectl get deployment web -o jsonpath="{.spec.template.spec.containers[0].image}"
```

## Step 5: Expose the application

```powershell
kubectl expose deployment web --type=NodePort --port=80
kubectl get service web
kubectl describe service web
minikube service web
```

**Explanation:** Pods receive temporary IP addresses. A Service uses labels to find matching Pods and provides a stable virtual IP and port. `NodePort` makes the Service accessible through a node port.

Check all networking values:

```powershell
kubectl get service web -o wide
kubectl get endpoints web
minikube service web --url
```

## Step 6: Externalize configuration

Create configuration:

```powershell
kubectl create configmap app-config `
  --from-literal=APP_ENV=dev `
  --from-literal=VERSION=v1 `
  --from-literal=LOG_LEVEL=debug
```

A Pod can consume the values with `envFrom`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-pod
spec:
  containers:
    - name: config-test
      image: busybox
      command: ["sh", "-c", "printenv; sleep 3600"]
      envFrom:
        - configMapRef:
            name: app-config
```

Apply and verify:

```powershell
kubectl apply -f config-pod.yaml
kubectl exec config-pod -- printenv LOG_LEVEL
kubectl exec config-pod -- printenv APP_ENV
```

**Explanation:** ConfigMaps separate configuration from container images. Restart or recreate Pods after changing injected environment variables.

## Step 7: Create credentials securely

```powershell
kubectl create secret generic db-secret `
  --from-literal=username=admin `
  --from-literal=password='change-me'

kubectl get secret db-secret
kubectl describe secret db-secret
kubectl get secret db-secret -o jsonpath="{.data.password}"
```

Decode the password with PowerShell:

```powershell
$encoded = kubectl get secret db-secret -o jsonpath="{.data.password}"
[System.Text.Encoding]::UTF8.GetString(
  [System.Convert]::FromBase64String($encoded)
)
```

**Explanation:** Secrets keep sensitive values separate from ordinary manifests. Kubernetes stores Secret data with base64 encoding, so base64 alone is not encryption. Protect access with RBAC and encryption features or a secret manager.

## Step 8: Add storage

Containers have a writable layer, but it is temporary: data in that layer is lost when the container is replaced. Kubernetes volumes make data available to containers at a mount path. The volume's lifetime depends on its type:

- `emptyDir` is temporary storage shared by containers in one Pod. It lasts for the Pod's lifetime, including container restarts, but is deleted when the Pod is removed.
- A `PersistentVolumeClaim` (PVC) requests storage independently of a Pod. Kubernetes binds it to, or dynamically provisions, a `PersistentVolume` (PV), allowing the data to outlive a Pod.
- ConfigMap and Secret volumes expose configuration files; they are not general-purpose persistent data storage.
- `hostPath` exposes a path on a node. It is node-specific and usually unsuitable for portable applications or multi-node clusters.

### Example 1: Share temporary storage with `emptyDir`

Create `emptydir-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: storage-demo
spec:
  containers:
    - name: nginx
      image: nginx
      volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumes:
    - name: data
      emptyDir: {}
```

Apply it and create a file in the mounted directory:

```powershell
kubectl apply -f emptydir-pod.yaml
kubectl wait --for=condition=Ready pod/storage-demo --timeout=120s
kubectl exec storage-demo -- sh -c "echo 'Hello from emptyDir' > /usr/share/nginx/html/index.html"
kubectl exec storage-demo -- cat /usr/share/nginx/html/index.html
```

Force the container to restart, then check the file again:

```powershell
kubectl exec storage-demo -- sh -c "kill 1"
kubectl get pod storage-demo -w
```

After the `RESTARTS` count increases and the Pod is `Running`, press `Ctrl+C` and verify:

```powershell
kubectl exec storage-demo -- cat /usr/share/nginx/html/index.html
```

The file remains because the same Pod and its `emptyDir` still exist. If the Pod is deleted, the volume and its contents are deleted too. `emptyDir` is useful for scratch space and sharing temporary files between containers, not for durable application data.

An in-memory `emptyDir` can be requested with `medium: Memory`:

```yaml
emptyDir:
  medium: Memory
  sizeLimit: 64Mi
```

Memory-backed volume usage counts against the memory available to the Pod, so set a sensible size and resource limit.

### Example 2: Keep data when a Pod is replaced with a PVC

First check that the cluster has a StorageClass:

```powershell
kubectl get storageclass
```

Minikube normally provides a default StorageClass. Create `storage-pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: web-content
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

Apply the claim and inspect its status:

```powershell
kubectl apply -f storage-pvc.yaml
kubectl get pvc web-content
```

Some StorageClasses bind a claim immediately; others use delayed binding and keep it `Pending` until a Pod is scheduled to use it. Continue with the Deployment below, then check that the claim becomes `Bound`. `ReadWriteOnce` generally means the volume can be mounted read-write by workloads on one node at a time; it does not necessarily mean only one Pod can mount it on that node. Supported modes depend on the storage provider.

Create `storage-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: storage-web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: storage-web
  template:
    metadata:
      labels:
        app: storage-web
    spec:
      containers:
        - name: nginx
          image: nginx
          volumeMounts:
            - name: web-content
              mountPath: /usr/share/nginx/html
      volumes:
        - name: web-content
          persistentVolumeClaim:
            claimName: web-content
```

Apply it, write a file to the mounted path, and verify it:

```powershell
kubectl apply -f storage-deployment.yaml
kubectl rollout status deployment/storage-web
kubectl get pvc web-content
$pod = kubectl get pods -l app=storage-web -o jsonpath="{.items[0].metadata.name}"
kubectl exec $pod -- sh -c "echo 'This survives Pod replacement' > /usr/share/nginx/html/index.html"
kubectl exec $pod -- cat /usr/share/nginx/html/index.html
```

Replace the Pod through its Deployment and read the file from the new Pod:

```powershell
kubectl rollout restart deployment/storage-web
kubectl rollout status deployment/storage-web
$newPod = kubectl get pods -l app=storage-web -o jsonpath="{.items[0].metadata.name}"
kubectl exec $newPod -- cat /usr/share/nginx/html/index.html
```

The content remains because the replacement Pod mounts the same PVC. PVCs are namespaced, so the Pod and claim must be in the same namespace. The StorageClass and storage provider determine how the backing volume is created.

### Example 3: Mount configuration as a file

A ConfigMap can be mounted as files when an application expects configuration on disk:

```powershell
kubectl create configmap site-settings --from-literal=message="Hello from a ConfigMap"
```

Add this to a Pod's `spec`:

```yaml
volumes:
  - name: settings
    configMap:
      name: site-settings
containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "cat /etc/settings/message; sleep 3600"]
    volumeMounts:
      - name: settings
        mountPath: /etc/settings
        readOnly: true
```

The key `message` appears as `/etc/settings/message`. This is a configuration volume, not a place to store files written by the application.

### How PVs and PVCs fit together

1. A workload refers to a PVC by name in `spec.volumes`.
2. The PVC requests capacity and an access mode.
3. Kubernetes binds the claim to an available PV or asks the selected StorageClass to provision one.
4. The kubelet mounts the volume into the container at `volumeMounts.mountPath`.
5. Pods can be replaced while the claim and backing storage remain.

The repository includes a MySQL example using a claim and a Deployment: [mysql-pvc.yaml](./mysql-pvc.yaml) and [mysql-deployment.yaml](./mysql-deployment.yaml). Review the storage claim and `persistentVolumeClaim` volume reference before applying those database resources.

### Storage cleanup

Remove the temporary Pod and example configuration when finished:

```powershell
kubectl delete pod storage-demo --ignore-not-found
kubectl delete configmap site-settings --ignore-not-found
```

For the PVC example, delete the Deployment first. Delete the PVC only when you are certain the stored data is no longer needed:

```powershell
kubectl delete deployment storage-web
# Destructive to the claim's data in many storage configurations:
kubectl delete pvc web-content
```

PVC deletion may cause the backing volume or its data to be deleted, depending on the StorageClass reclaim policy. Check the policy and take backups before removing production claims.

## Step 9: Practice scheduling with Kind

Kind can provide multiple worker nodes, making scheduling exercises easier to observe.

### 1. Create the Kind cluster

The repository includes [kind-cluster.yaml](./kind-cluster.yaml), which creates one control-plane node and two worker nodes.

 kind-cluster.yaml
```
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4

nodes:
- role: control-plane
- role: worker
- role: worker
```



```powershell
kind create cluster --name learning-cluster --config kind-cluster.yaml
kubectl cluster-info
kubectl get nodes --show-labels
```

The cluster should contain:

```text
learning-cluster-control-plane
learning-cluster-worker
learning-cluster-worker2
```

If the nodes are not ready, wait briefly and rerun:

```powershell
kubectl get nodes
```

### 2. Add a label to a worker node

Label `learning-cluster-worker` with a scheduling attribute:

```powershell
kubectl label node learning-cluster-worker workload=web --overwrite
kubectl get node learning-cluster-worker --show-labels
```

Create `scheduled-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: scheduled-nginx
spec:
  nodeSelector:
    workload: web
  containers:
    - name: nginx
      image: nginx
```

Apply and verify the result:

```powershell
kubectl apply -f scheduled-pod.yaml
kubectl get pod scheduled-nginx -o wide
kubectl describe pod scheduled-nginx
```

The Pod should run on `learning-cluster-worker`.

### 3. Observe a failed scheduling match

Remove the worker label:

```powershell
kubectl label node learning-cluster-worker workload-
kubectl delete pod scheduled-nginx
kubectl apply -f scheduled-pod.yaml
kubectl get pod scheduled-nginx -o wide
kubectl describe pod scheduled-nginx
```

The Pod should remain `Pending` because no node matches `workload=web`.

Restore the label:

```powershell
kubectl label node learning-cluster-worker workload=web --overwrite
kubectl get pod scheduled-nginx -o wide
```

The scheduler should place the Pod on `learning-cluster-worker`.

### 4. Practice taints and tolerations

Add a taint to the first worker:

```powershell
kubectl taint node learning-cluster-worker lab=true:NoSchedule --overwrite
```

Create `untolerated-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: untolerated
spec:
  containers:
    - name: nginx
      image: nginx
```

Apply it:

```powershell
kubectl apply -f untolerated-pod.yaml
kubectl get pod untolerated -o wide
```

Create `tolerated-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: tolerated
spec:
  tolerations:
    - key: lab
      operator: Equal
      value: "true"
      effect: NoSchedule
  containers:
    - name: nginx
      image: nginx
```

Apply and observe both Pods:

```powershell
kubectl apply -f tolerated-pod.yaml
kubectl get pods -o wide
```

The toleration permits placement on the tainted worker but does not require it, so the tolerated Pod may run on another worker.

### 5. Practice manual scheduling

Create `manually-scheduled-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: manually-scheduled-nginx
spec:
  nodeName: learning-cluster-worker2
  containers:
    - name: nginx
      image: nginx
```

Apply and verify:

```powershell
kubectl apply -f manually-scheduled-pod.yaml
kubectl get pod manually-scheduled-nginx -o wide
```

The Pod should run directly on `learning-cluster-worker2`. `nodeName` bypasses the normal scheduler.

### 6. Clean up the lab

Remove the taint and all lab Pods:

```powershell
kubectl taint node learning-cluster-worker lab=true:NoSchedule-
kubectl label node learning-cluster-worker workload-
kubectl delete pod scheduled-nginx untolerated tolerated manually-scheduled-nginx
```

If the cluster is no longer needed:

```powershell
kind delete cluster --name learning-cluster
```

**Explanation:** The scheduler selects nodes using labels, taints, tolerations, affinity, and available resources. `nodeSelector` is a hard label requirement, taints repel Pods, tolerations allow matching Pods to ignore taints, and `nodeName` bypasses normal scheduling.

## Step 10: Practice daily troubleshooting

```powershell
kubectl get all
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl top nodes
kubectl top pods
kubectl get events --sort-by=.metadata.creationTimestamp
```

To save and redeploy a resource:

```powershell
kubectl get deployment web -o yaml > web-backup.yaml
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > deployment.yaml
kubectl apply -f deployment.yaml
```

**Explanation:** `describe` is useful for scheduling and lifecycle problems, `logs` exposes application errors, and events explain most common deployment failures.

## Step 11: Configure HTTP routing with Ingress

Enable the controller:

```powershell
minikube addons enable ingress
kubectl get pods -n ingress-nginx
kubectl wait --namespace ingress-nginx `
  --for=condition=Ready pod `
  --selector=app.kubernetes.io/component=controller `
  --timeout=120s
```

Confirm the application Deployment and Service exist. The Ingress routes requests to the `web` Service, so that Service must have at least one ready backend Pod:

```powershell
kubectl get deployment web
kubectl get service web
kubectl get endpoints web
```

If either the Deployment or Service is missing, create or update them:

```powershell
kubectl create deployment web --image=nginx:1.25 --dry-run=client -o yaml | kubectl apply -f -
kubectl expose deployment web --name=web --port=80 --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout status deployment/web
kubectl get endpoints web
```

The endpoints output should contain one or more Pod IP addresses. If it is empty, check the Deployment and Pods before continuing:

```powershell
kubectl get deployment web
kubectl get pods -l app=web -o wide
kubectl describe deployment web
```

Create `ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
spec:
  rules:
    - host: practice.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

Apply and test:

```powershell
kubectl apply -f ingress.yaml
kubectl get ingress
kubectl describe ingress web-ingress
curl.exe -i http://practice.local/
```

The Ingress should show host `practice.local`, address the Minikube node, and backend `web:80`. If the browser reports `ERR_CONNECTION_REFUSED` or `curl.exe` cannot connect, diagnose the controller and route:

```powershell
kubectl get pods -n ingress-nginx
kubectl get service -n ingress-nginx
kubectl get ingress web-ingress
kubectl get endpoints web
```

The controller Pod should be `Running` and `Ready`, and the `web` Service should have endpoints. In some Windows or container-runtime setups, the Minikube IP is not reachable directly from the host. Forward a local port to the Ingress controller instead.

In one PowerShell window, start the port-forward and leave it running:

```powershell
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80
```

In a second PowerShell window, test the route while supplying the Ingress host header:

```powershell
curl.exe -i -H "Host: practice.local" http://127.0.0.1:8080/
```

To open the same route in a browser using `http://practice.local:8080/`, ensure `practice.local` resolves to `127.0.0.1`. If it does not, add this line to the Windows hosts file (`C:\Windows\System32\drivers\etc\hosts`, editing as Administrator):

```text
127.0.0.1 practice.local
```

Keep the port-forward window open while using the browser. Stop it with `Ctrl+C` when finished. The port-forward is local to this computer and is a workaround for host-to-cluster networking; it does not expose the application to other machines.

**Explanation:** An Ingress resource defines HTTP routes. An Ingress controller implements those routes and forwards traffic to Services. Host names or paths can select different backends.

## Step 12: Add health checks and resources

Health probes allow Kubernetes to check whether an application is ready to receive traffic and whether it is still healthy. Resource requests and limits tell the scheduler how much CPU and memory the container needs and how much it may use.

### 1. Create a Deployment with health probes

Create `health-demo.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: health-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: health-demo
  template:
    metadata:
      labels:
        app: health-demo
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "250m"
              memory: "256Mi"
```

Apply the Deployment:

```powershell
kubectl apply -f health-demo.yaml
```

Watch the Pods change from `Pending` or `ContainerCreating` to `Running`:

```powershell
kubectl get pods -l app=health-demo -w
```

Press `Ctrl+C` after both Pods show `READY 1/1`.

**Explanation:**

- `initialDelaySeconds` tells Kubernetes to wait before starting probe checks.
- `periodSeconds` controls how often the probe runs.
- `timeoutSeconds` sets how long a probe may wait for a response.
- `failureThreshold` is the number of consecutive failures required before Kubernetes takes action.
- `100m` means 100 millicores, or 0.1 CPU core.
- `128Mi` means 128 mebibytes of memory.

### 2. Expose the Deployment

Create `health-demo-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: health-demo
spec:
  selector:
    app: health-demo
  ports:
    - port: 80
      targetPort: 80
```

Apply and inspect it:

```powershell
kubectl apply -f health-demo-service.yaml
kubectl get service health-demo
kubectl get endpoints health-demo
```

Both ready Pods should appear in the Service endpoints. If a Pod is not ready, it should not appear as an endpoint.

### 3. Inspect the probes and resources

List the Pods:

```powershell
kubectl get pods -l app=health-demo -o wide
```

Choose a Pod name and describe it:

```powershell
kubectl describe pod <pod-name>
```

Inside the output, look for:

- `Liveness:` showing the HTTP probe
- `Readiness:` showing the HTTP probe
- `Requests:` showing reserved CPU and memory
- `Limits:` showing maximum CPU and memory
- Recent probe or lifecycle events

You can also view the effective container configuration:

```powershell
kubectl get pod <pod-name> `
  -o jsonpath='{range .spec.containers[*]}{.name}{"\n"}{.resources}{"\n"}{.livenessProbe}{"\n"}{.readinessProbe}{"\n"}{end}'
```

### 4. Understand liveness

A liveness probe answers: **Is the container still alive?**

When a liveness probe fails repeatedly, Kubernetes restarts the container. This is useful when an application becomes deadlocked or cannot recover but is still running as a process.

The container restart count can be checked with:

```powershell
kubectl get pods -l app=health-demo
```

Read the `RESTARTS` column. A successful liveness probe normally keeps the count at `0`.

### 5. Understand readiness

A readiness probe answers: **Is this container ready to receive traffic?**

When readiness fails:

- The Pod remains running.
- Kubernetes removes the Pod from matching Service endpoints.
- The container is not automatically restarted.
- The Pod becomes ready again when the probe succeeds.

This separates a temporary application problem from a container failure.

### 6. Test readiness behavior

Edit the Deployment with a deliberately broken readiness path:

```powershell
kubectl patch deployment health-demo --type='json' `
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/not-ready"}]'
```

Wait for the rollout and inspect the results:

```powershell
kubectl rollout status deployment/health-demo
kubectl get pods -l app=health-demo
kubectl get endpoints health-demo
kubectl describe pod -l app=health-demo
```

The Pods may remain `Running` but show `READY 0/1`. Because `/not-ready` does not exist in the default Nginx site, it should return HTTP `404`, which Kubernetes does not treat as ready.

Restore the working readiness path:

```powershell
kubectl patch deployment health-demo --type='json' `
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/"}]'

kubectl rollout status deployment/health-demo
kubectl get pods -l app=health-demo
kubectl get endpoints health-demo
```

The Pods should return to `READY 1/1` and reappear in the endpoints.

### 7. Test liveness behavior

Use a deliberately broken liveness path:

```powershell
kubectl patch deployment health-demo --type='json' `
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/httpGet/path","value":"/not-live"}]'

kubectl rollout status deployment/health-demo
```

Watch restarts:

```powershell
kubectl get pods -l app=health-demo -w
```

After several failed probes, the container restart count should increase and the Pod should temporarily be `Running` with `0/1` Ready containers. Press `Ctrl+C` after observing the behavior.

Restore the working liveness path:

```powershell
kubectl patch deployment health-demo --type='json' `
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/httpGet/path","value":"/"}]'

kubectl rollout status deployment/health-demo
kubectl get pods -l app=health-demo
```

Restoring the probe does not clear the existing restart count, but new containers should remain healthy and the Pods should become ready again.

### 8. Observe resource usage

If metrics are available in the cluster:

```powershell
kubectl top pod -l app=health-demo
kubectl top nodes
```

If `kubectl top` reports that metrics are unavailable, the Deployment can still use requests and limits; Metrics Server may need to be installed separately.

**Explanation of resource scheduling:**

- **Requests** are the resources Kubernetes reserves for a container. The scheduler uses requests to decide whether a node has enough capacity.
- **Limits** are the maximum resources a container may consume. A CPU limit throttles CPU usage; a memory limit exceeding the limit may terminate the container with an `OOMKilled` reason.
- Requests and limits do not start or stop the container themselves.
- Setting requests too high can leave Pods `Pending` when no node has enough reserved capacity.
- Setting limits too low can cause CPU throttling or memory termination.

### 9. Verify resource settings

```powershell
kubectl get deployment health-demo -o yaml
kubectl describe deployment health-demo
kubectl get pod -l app=health-demo
```

Confirm that all running Pods match the requested resources and both health probes.

### 10. Clean up

```powershell
kubectl delete service health-demo
kubectl delete deployment health-demo
kubectl delete -f health-demo.yaml --ignore-not-found
Remove-Item health-demo.yaml, health-demo-service.yaml -ErrorAction SilentlyContinue
```

## Cleanup

Remove lab resources:

```powershell
kubectl delete deployment web nginx api --ignore-not-found
kubectl delete service web nginx api --ignore-not-found
kubectl delete ingress web-ingress --ignore-not-found
kubectl delete configmap app-config --ignore-not-found
kubectl delete secret db-secret --ignore-not-found
kubectl delete pod nginx-pod config-pod --ignore-not-found
```

Stop or delete the cluster:

```powershell
minikube stop
# Remove the complete Minikube cluster:
minikube delete
```

---

# Module 1: Kubernetes Fundamentals

## Learn

- Introduction to Kubernetes
- Architecture
- Control Plane
- Worker Nodes
- Containers vs Virtual Machines

## Lab 1: Create Your First Cluster

### Objectives

```powershell
minikube start
kubectl cluster-info
kubectl get nodes
kubectl get namespaces
```

### Verify

Expected output:

```text
NAME       STATUS   ROLES
minikube   Ready    control-plane
```

### Challenge

Answer the following:

1. What is the Control Plane?
2. How many nodes exist in the cluster?

### Answers

1. The Control Plane is the set of Kubernetes components that manage the cluster and maintain its desired state. It includes the API server, etcd, scheduler, controller manager, and, in newer distributions, the cloud-controller-manager. It makes cluster-level decisions but generally does not run application Pods.
2. The answer is the number of nodes returned by `kubectl get nodes`. With a standard Minikube cluster, the output should contain one node named `minikube`.

---

# Module 2: Pods

## Learn

- Pod concept
- Multi-container Pods
- Executing commands inside Pods

## Lab 2: Create an NGINX Pod

Create `pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
  - name: nginx
    image: nginx
```

Deploy:

```powershell
kubectl apply -f pod.yaml
kubectl get pods
```

Inspect:

```powershell
kubectl describe pod nginx-pod
kubectl logs nginx-pod
```

Exec into Pod:

```powershell
kubectl exec -it nginx-pod -- sh
```

### Challenge

Find the NGINX version:

```bash
nginx -v
```

### Answer

Run the command inside the container:

```powershell
kubectl exec nginx-pod -- nginx -v
```

The output will be in this format:

```text
nginx version: nginx/1.29.x
```

The exact version depends on the image tag resolved by the `nginx` image. For a reproducible version, use an explicit image tag such as `nginx:1.29` instead of `nginx:latest`.

---

# Module 3: ReplicaSets

## Learn

- Desired State
- Self-Healing
- High Availability

## Lab 3: Replicate NGINX

Create a ReplicaSet with:

```yaml
replicas: 3
```

Deploy:

```powershell
kubectl apply -f replicaset.yaml
kubectl get rs
kubectl get pods
```

Delete a Pod:

```powershell
kubectl delete pod <pod-name>
```

Observe:

```powershell
kubectl get pods -w
```

### Challenge

Explain why the deleted Pod was recreated automatically.

### Answer

The ReplicaSet controller continuously compares the number of matching Pods with the `spec.replicas` value. When you delete a Pod, the actual number becomes lower than the desired number, so the controller creates a replacement Pod. This behavior is called **self-healing**. The new Pod receives a new name and IP address, but it is created from the same Pod template.

---

# Module 4: Deployments

## Learn

- Rollouts
- Rollbacks
- Revision History

## Lab 4: Deployment Lifecycle

Create deployment:

```powershell
kubectl create deployment web --image=nginx:1.25
```

Scale:

```powershell
kubectl scale deployment web --replicas=5
```

Upgrade:

```powershell
kubectl set image deployment/web nginx=nginx:1.26
```

View history:

```powershell
kubectl rollout history deployment web
```

Rollback:

```powershell
kubectl rollout undo deployment web
```

### Challenge

Add a change cause:

```powershell
kubectl annotate deployment web kubernetes.io/change-cause="Upgrade nginx"
```

### Answer

Add the rollout annotation before changing the image or directly after the change:

```powershell
kubectl annotate deployment web kubernetes.io/change-cause="Upgrade nginx"
kubectl rollout history deployment web
```

The annotation is associated with the Deployment revision and appears in the rollout history. It can be used to record the reason for each change. Verify it for a specific revision with:

```powershell
kubectl rollout history deployment web --revision=1
```

---

# Module 5: Services and Networking

## Learn

- ClusterIP
- NodePort
- LoadBalancer
- Service discovery and DNS
- NetworkPolicy

## Lab 5: Expose an Application

Create deployment:

```powershell
kubectl create deployment web --image=nginx
```

Expose it:

```powershell
kubectl expose deployment web --type=NodePort --port=80
```

View service:

```powershell
kubectl get svc
```

Open in browser:

```powershell
minikube service web
```

### Challenge

Find:

- Cluster IP
- NodePort
- External URL generated by Minikube

### Answers

```powershell
kubectl get service web
kubectl describe service web
```

- `CLUSTER-IP` is shown by `kubectl get service web` and is the stable virtual address used by Pods inside the cluster.
- `NODEPORT` is the port exposed on the node. It is a number in the range configured by Kubernetes, commonly in the 30000–32767 range.
- `minikube service web --url` displays the external URL generated for the service.

You can open the service directly from PowerShell with:

```powershell
minikube service web
```

## Lab 5B: Explore Services, DNS, and Network Policies

This lab uses its own Namespace so it does not change the earlier `web` Service. It compares an internal ClusterIP Service with a NodePort Service, tests Kubernetes Service DNS from a Pod, and demonstrates how NetworkPolicy can restrict Pod traffic.

### 1. Create an isolated namespace and a sample application

```powershell
kubectl create namespace networking-lab
kubectl create deployment web -n networking-lab --image=nginx:1.25 --replicas=2
kubectl rollout status deployment/web -n networking-lab
kubectl get pods -n networking-lab -o wide
```

Wait until both Pods show `Running` and `READY 1/1`. A Deployment manages the replicas; Services use the matching `app=web` labels to find them.

### 2. Create ClusterIP and NodePort Services

Create a ClusterIP Service for in-cluster access:

```powershell
kubectl expose deployment web -n networking-lab `
  --name=web --type=ClusterIP --port=80 --target-port=80
```

Create a NodePort Service for access through a node port:

```powershell
kubectl expose deployment web -n networking-lab `
  --name=web-nodeport --type=NodePort --port=80 --target-port=80
```

Inspect both Services and their endpoints:

```powershell
kubectl get services -n networking-lab -o wide
kubectl get endpoints -n networking-lab
```

Both Services should have endpoints corresponding to the ready `web` Pods. The `web` Service should have type `ClusterIP`; the `web-nodeport` Service should show a port mapping such as `80:30xxx/TCP`.

### 3. Compare ClusterIP and NodePort access

A ClusterIP is reachable only from inside the cluster. Start a temporary client Pod:

```powershell
kubectl run net-client -n networking-lab `
  --image=busybox:1.36 --restart=Never `
  --command -- sh -c "sleep 3600"
kubectl wait -n networking-lab --for=condition=Ready pod/net-client --timeout=90s
```

Request the application through its ClusterIP Service name:

```powershell
kubectl exec -n networking-lab net-client -- `
  wget -T 5 -qO- http://web/
```

The response should contain the default NGINX welcome page HTML. This request stays inside the cluster; the Pod does not need to know the changing IP addresses of the backend Pods.

A NodePort exposes the Service on a port on each node. On Minikube, get a host-accessible URL and test it:

```powershell
kubectl get service web-nodeport -n networking-lab
minikube service web-nodeport -n networking-lab --url
```

Open the printed URL in a browser or request it with `curl.exe`. Depending on the Minikube driver, `minikube service --url` may keep running to provide a tunnel; leave that terminal open while testing. A ClusterIP is for internal access, while NodePort provides node-level access and typically sits behind a load balancer in production.

### 4. Discover a Service using Kubernetes DNS

Kubernetes DNS gives Services stable names. Query the short Service name from the client Pod:

```powershell
kubectl exec -n networking-lab net-client -- nslookup web
```

The DNS response should include the ClusterIP for `web`. A Service can also be addressed by its fully qualified name:

```text
web.networking-lab.svc.cluster.local
```

Test that fully qualified name:

```powershell
kubectl exec -n networking-lab net-client -- `
  wget -T 5 -qO- http://web.networking-lab.svc.cluster.local/
```

The fully qualified form is useful when connecting across Namespaces. Within the same Namespace, clients can normally use just the Service name.

### 5. Check whether the cluster enforces NetworkPolicy

NetworkPolicy support depends on the cluster's network plugin (CNI). Some local-cluster configurations accept NetworkPolicy objects but do not enforce them. The following test is meaningful only when the CNI supports NetworkPolicy enforcement.

Create a second client Pod to compare allowed and disallowed traffic:

```powershell
kubectl run net-outsider -n networking-lab `
  --image=busybox:1.36 --restart=Never `
  --command -- sh -c "sleep 3600"
kubectl wait -n networking-lab --for=condition=Ready pod/net-outsider --timeout=90s
```

Create `default-deny-ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: networking-lab
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

Apply the policy. It selects every Pod in this Namespace and denies ingress to them:

```powershell
kubectl apply -f default-deny-ingress.yaml
kubectl get networkpolicy -n networking-lab
```

Create `allow-client-to-web.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-client-to-web
  namespace: networking-lab
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: net-client
      ports:
        - protocol: TCP
          port: 80
```

Apply it and test both clients:

```powershell
kubectl apply -f allow-client-to-web.yaml
kubectl exec -n networking-lab net-client -- `
  wget -T 5 -qO- http://web/
kubectl exec -n networking-lab net-outsider -- `
  wget -T 3 -qO- http://web/
```

The `net-client` request should succeed. The `net-outsider` request should time out or fail because it is not allowed by the policy. If both requests succeed, the cluster's CNI may not enforce NetworkPolicy; do not treat that result as a working isolation test. NetworkPolicies are additive, and this policy allows only matching client Pods to connect to the selected `app=web` Pods on TCP port 80. It does not restrict egress.

### 6. Clean up

Delete the lab Namespace to remove its Deployments, Services, Pods, and NetworkPolicies:

```powershell
kubectl delete namespace networking-lab
```

Delete the two policy manifest files from the repository directory if you created them there:

```powershell
Remove-Item default-deny-ingress.yaml, allow-client-to-web.yaml -ErrorAction SilentlyContinue
```

### Services and Networking References

- [NodePort Service](https://www.geeksforgeeks.org/devops/kubernetes-nodeport-service/)
- [Cluster IP vs Node-Port](https://www.geeksforgeeks.org/devops/kubernetes-cluster-ip-vs-node-port/)
- [Service](https://www.geeksforgeeks.org/devops/kubernetes-services/)
- [Service DNS](https://www.geeksforgeeks.org/devops/kubernetes-service-dns/)
- [Network Policies](https://www.geeksforgeeks.org/devops/how-to-use-kubernetes-network-policies/)

---

# Module 6: ConfigMaps

## Learn

- Application Configuration
- Externalized Settings

## Lab 6: Environment Variables

Create ConfigMap:

```powershell
kubectl create configmap app-config `
  --from-literal=APP_ENV=dev `
  --from-literal=VERSION=v1
```

View:

```powershell
kubectl describe configmap app-config
```

Mount it into a Pod and verify:

```bash
printenv
```

### Challenge

Add another variable:

```text
LOG_LEVEL=debug
```

and verify it appears inside the Pod.

### Answer

Create or update the ConfigMap:

```powershell
kubectl create configmap app-config `
  --from-literal=APP_ENV=dev `
  --from-literal=VERSION=v1 `
  --from-literal=LOG_LEVEL=debug `
  --dry-run=client -o yaml | kubectl apply -f -
```

Verify the stored value:

```powershell
kubectl get configmap app-config -o yaml
kubectl describe configmap app-config
```

For existing Pods to receive the new variable, the Pod must be restarted or recreated. For a simple test Pod, add `envFrom`:

```yaml
spec:
  containers:
    - name: test
      image: busybox
      command: ["sh", "-c", "printenv; sleep 3600"]
      envFrom:
        - configMapRef:
            name: app-config
```

Then verify:

```powershell
kubectl exec <pod-name> -- printenv LOG_LEVEL
```

The output should be `debug`.

---

# Module 7: Secrets

## Learn

- Sensitive Configuration
- Base64 Encoding

## Lab 7: Credentials Management

Create Secret:

```powershell
kubectl create secret generic db-secret `
  --from-literal=username=admin `
  --from-literal=password='change-me'
```

View Secret:

```powershell
kubectl get secret db-secret
```

Retrieve encoded password:

```powershell
kubectl get secret db-secret -o jsonpath="{.data.password}"
```

### Challenge

Decode using PowerShell:

```powershell
[System.Text.Encoding]::UTF8.GetString(
    [System.Convert]::FromBase64String("<secret>")
)
```

### Answer

Retrieve and decode the password in one PowerShell command:

```powershell
$encodedPassword = kubectl get secret db-secret `
  -o jsonpath="{.data.password}"

[System.Text.Encoding]::UTF8.GetString(
  [System.Convert]::FromBase64String($encodedPassword)
)
```

Alternatively, retrieve every Secret value as YAML:

```powershell
kubectl get secret db-secret -o yaml
```

This shows encoded values, not plaintext values. Secrets should be used together with Kubernetes access controls and encryption or an external secret-management service. Base64 is reversible and does not itself provide encryption.

---

# Module 8: Volumes

## Learn

- Persistent Storage
- Data Survivability

## Lab 8: Persist Website Data

Add a volume:

```yaml
volumes:
  - name: data
    emptyDir: {}
```

Mount it:

```yaml
volumeMounts:
  - mountPath: /usr/share/nginx/html
    name: data
```

Create a file:

```bash
echo "Hello Kubernetes" > /usr/share/nginx/html/index.html
```

Restart the Pod.

### Challenge

Determine whether the file survives the restart and explain why.

### Answer

The file survives a container restart if it is written inside an `emptyDir` mounted into the container. The `emptyDir` belongs to the Pod and remains while the Pod exists, even when a container in the Pod stops and restarts.

Test it by restarting or replacing the container:

```powershell
kubectl exec <pod-name> -- sh -c "echo 'Hello Kubernetes' > /usr/share/nginx/html/index.html"
kubectl exec <pod-name> -- cat /usr/share/nginx/html/index.html
kubectl delete pod <pod-name>
```

After recreating the Pod, the file will be lost because a new Pod also receives a new `emptyDir`. Use a `PersistentVolume` and `PersistentVolumeClaim` when data must survive Pod replacement or deletion.

---

# Module 9: Kubectl Mastery

## Learn

- Debugging
- Inspection
- Manifest Generation

## Lab 9: Daily Operations

Practice:

```powershell
kubectl get all
kubectl describe pod <pod>
kubectl logs <pod>
kubectl top nodes
kubectl top pods
```

Export a resource:

```powershell
kubectl get deployment web -o yaml
```

Generate a manifest:

```powershell
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml
```

### Challenge

Save the generated YAML and redeploy it using:

```powershell
kubectl apply -f deployment.yaml
```

### Answer

Generate and save the manifest, and then apply it:

```powershell
kubectl create deployment nginx --image=nginx `
  --dry-run=client -o yaml > deployment.yaml

kubectl apply -f deployment.yaml
kubectl get deployments nginx
kubectl get pods
```

The first command does not create resources; it only prints a Deployment manifest to a file. `kubectl apply -f deployment.yaml` creates or updates the resource declared in the file.

---

# Module 10: Ingress

## Learn

- HTTP Routing
- Host-Based Routing
- Path-Based Routing

## Lab 10: Route Traffic with Ingress

Enable Ingress:

```powershell
minikube addons enable ingress
```

Deploy application:

```powershell
kubectl create deployment web --image=nginx
kubectl expose deployment web --port=80
```

Create `ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
spec:
  rules:
  - host: practice.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
```

Apply:

```powershell
kubectl apply -f ingress.yaml
```

Test:

```powershell
curl http://practice.local
```

### Challenge

Create another service and route it through:

```text
/api
```

using the same Ingress object.

### Answer

Create and expose a second application:

```powershell
kubectl create deployment api --image=nginx
kubectl expose deployment api --port=80
```

Add an `/api` path to the existing Ingress:

```yaml
spec:
  rules:
    - host: practice.local
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

Apply and test:

```powershell
kubectl apply -f ingress.yaml
curl http://practice.local/api
curl http://practice.local/
```

More-specific paths should be placed before `/` when configuring routing. The Ingress controller chooses the matching rule and forwards the request to the selected Service.

---

# Module 11: Production Readiness

## Learn

- Liveness Probes
- Readiness Probes
- Resource Requests
- Resource Limits

## Lab 11: Add Health Checks

Add probes:

```yaml
livenessProbe:
  httpGet:
    path: /
    port: 80

readinessProbe:
  httpGet:
    path: /
    port: 80
```

Add resources:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

Verify:

```powershell
kubectl describe pod
```

### Challenge

Intentionally misconfigure the readiness probe and observe deployment behavior.

### Answer

Set the readiness probe to a path that does not exist, such as `/not-ready`:

```yaml
readinessProbe:
  httpGet:
    path: /not-ready
    port: 80
  initialDelaySeconds: 5
  periodSeconds: 5
```

Apply the change, then observe:

```powershell
kubectl apply -f deployment.yaml
kubectl get pods
kubectl describe pod <pod-name>
kubectl get endpoints
```

The container will usually remain running, but the readiness probe will fail and the Pod will not become `Ready`. Kubernetes removes a not-ready Pod from matching Service endpoints, so it will not receive application traffic. A misconfigured liveness probe is more serious: repeated probe failures cause Kubernetes to restart the container.

Fix the probe and verify recovery:

```powershell
kubectl set image deployment/web nginx=nginx
kubectl rollout status deployment/web
kubectl get pods
```

---

# Module 12: Scheduling

## Learn

- Default Kubernetes scheduler
- Manual scheduling
- Node labels and `nodeSelector`
- Taints and tolerations
- Node affinity
- Pod resource requests and scheduling

### Scheduling References

- [Manual Scheduling](https://www.geeksforgeeks.org/devops/manual-scheduling-in-kubernetes/)
- [Taints and Tolerations](https://www.geeksforgeeks.org/devops/how-to-use-kubernetes-taints-and-tolerations/)
- [Node Affinity](https://www.geeksforgeeks.org/devops/node-affinity-in-kubernetes/)

Scheduling determines which node should run an unscheduled Pod. The default scheduler considers available CPU and memory, node labels, taints, tolerations, affinity rules, and Pod requirements. The scheduler does not start containers itself; the selected node's kubelet starts them.

## Lab 12A: Place a Pod on a Specific Node

Single-node Minikube clusters may be used for the following lab:

```powershell
kubectl get nodes
kubectl label node minikube workload=web --overwrite
```

Create `scheduled-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: scheduled-nginx
spec:
  nodeSelector:
    workload: web
  containers:
    - name: nginx
      image: nginx
```

Apply and verify:

```powershell
kubectl apply -f scheduled-pod.yaml
kubectl get pod scheduled-nginx -o wide
kubectl describe pod scheduled-nginx
```

**Explanation:** `nodeSelector` only schedules the Pod on nodes whose labels match every requested key/value pair. Remove the matching label to see the Pod remain `Pending`, then restore it:

```powershell
kubectl label node minikube workload-
kubectl delete pod scheduled-nginx
kubectl apply -f scheduled-pod.yaml
kubectl get pod scheduled-nginx

kubectl label node minikube workload=web --overwrite
kubectl delete pod scheduled-nginx
kubectl apply -f scheduled-pod.yaml
```

## Lab 12B: Use Manual Scheduling

A Pod can bypass the normal scheduler with `nodeName`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: manually-scheduled-nginx
spec:
  nodeName: minikube
  containers:
    - name: nginx
      image: nginx
```

Apply and verify:

```powershell
kubectl apply -f manually-scheduled-pod.yaml
kubectl get pod manually-scheduled-nginx -o wide
```

**Explanation:** `nodeName` is an explicit assignment, not a request or a preference. Kubernetes does not perform normal scheduler filtering or resource checks in the same way. Manual scheduling should be used only when necessary, such as static Pod or debugging scenarios.

## Lab 12C: Taints and Tolerations

Taints keep Pods away from a node. Tolerations allow matching Pods to be scheduled there.

Inspect existing taints:

```powershell
kubectl describe node minikube | Select-String -Pattern "Taints"
```

On a standard local Minikube node, apply a test taint:

```powershell
kubectl taint node minikube scheduling-test=true:NoSchedule --overwrite
```

Create a Pod **without** a toleration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-toleration
spec:
  containers:
    - name: nginx
      image: nginx
```

Create a matching toleration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: with-toleration
spec:
  tolerations:
    - key: scheduling-test
      operator: Equal
      value: "true"
      effect: NoSchedule
  containers:
    - name: nginx
      image: nginx
```

Observe both Pods:

```powershell
kubectl apply -f no-toleration.yaml
kubectl apply -f with-toleration.yaml
kubectl get pods -o wide
kubectl describe pod no-toleration
kubectl describe pod with-toleration
```

A Pod with a toleration may still run on another node if scheduling is not preferred. Tolerations do not force a Pod onto a tainted node.

Clean up the taint:

```powershell
kubectl taint node minikube scheduling-test=true:NoSchedule-
kubectl delete pod no-toleration with-toleration
kubectl label node minikube workload-
```

**Effect meanings:**

- `NoSchedule`: do not schedule new Pods unless they tolerate the taint.
- `PreferNoSchedule`: avoid the node, but scheduling there is still possible.
- `NoExecute`: new Pods cannot schedule there and existing intolerant Pods may be evicted.

## Lab 12D: Node Affinity

Node affinity provides more expressive placement rules than `nodeSelector`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: affinity-nginx
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: workload
                operator: In
                values:
                  - web
  containers:
    - name: nginx
      image: nginx
```

Apply it after adding the required label:

```powershell
kubectl label node minikube workload=web --overwrite
kubectl apply -f affinity-pod.yaml
kubectl get pod affinity-nginx -o wide
kubectl label node minikube workload-
```

- `requiredDuringSchedulingIgnoredDuringExecution` is a hard requirement.
- `preferredDuringSchedulingIgnoredDuringExecution` is a preference, not a requirement.
- `IgnoredDuringExecution` means the node affinity does not evict already-running Pods if labels change.

### Challenge

1. Which scheduling field bypasses the scheduler?
2. What is the difference between a taint and a toleration?
3. What happens to an existing Pod when a required node label is removed?
4. Why might a Pod remain `Pending` even when a node is visible?

### Answers

1. `nodeName` assigns a Pod directly to a named node and bypasses normal scheduler selection.
2. A taint is placed on a node to repel Pods. A toleration is placed on a Pod to allow it to be considered for a matching tainted node. Neither configuration alone forces placement.
3. A Pod that is already running will normally continue running because its node affinity uses `IgnoredDuringExecution`. The Pod can be rescheduled only by pod replacement or eviction, and then the required affinity rule will apply.
4. Common reasons include insufficient CPU or memory, a mismatched `nodeSelector`, required affinity with no matching node, an untolerated taint, a volume that cannot attach, or an invalid Pod specification. Inspect it with `kubectl describe pod <pod-name>` and `kubectl get events`.

---

# Capstone Project

Build a complete Kubernetes application stack using everything learned.

## Capstone Step-by-Step Tutorial

1. Create and enter a namespace:

```powershell
kubectl create namespace lab
kubectl config set-context --current --namespace=lab
```

2. Create a ConfigMap and Secret:

```powershell
kubectl create configmap app-config --from-literal=APP_ENV=production -n lab
kubectl create secret generic db-secret `
  --from-literal=username=admin `
  --from-literal=password='change-me' `
  -n lab
```

3. Create a Deployment with three replicas, resource settings, and health probes:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: lab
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
          image: nginx:1.25
          ports:
            - containerPort: 80
          envFrom:
            - configMapRef:
                name: app-config
          livenessProbe:
            httpGet:
              path: /
              port: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
```

4. Expose the Deployment with a ClusterIP Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
  namespace: lab
spec:
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

5. Create an Ingress for `lab.local`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
  namespace: lab
spec:
  rules:
    - host: lab.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: nginx
                port:
                  number: 80
```

6. Apply all manifests:

```powershell
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-service.yaml
kubectl apply -f nginx-ingress.yaml
```

7. Verify the complete stack:

```powershell
kubectl get all -n lab
kubectl get configmap,secret,ingress -n lab
kubectl rollout status deployment/nginx -n lab
kubectl get endpoints nginx -n lab
kubectl describe ingress nginx-ingress -n lab
```

8. Upgrade and roll back:

```powershell
kubectl set image deployment/nginx nginx=nginx:1.26 -n lab
kubectl rollout status deployment/nginx -n lab
kubectl rollout undo deployment/nginx -n lab
kubectl rollout status deployment/nginx -n lab
```

9. Scale and observe recovery:

```powershell
kubectl scale deployment/nginx --replicas=10 -n lab
kubectl get pods -n lab -w
kubectl delete pod <one-pod-name> -n lab
kubectl get pods -n lab
```

**Capstone explanation:** The Namespace isolates resources, the ConfigMap and Secret separate configuration and credentials, the Deployment maintains three application replicas, the Service load-balances traffic between them, and the Ingress provides HTTP routing. Probes protect availability, while requests and limits control scheduling and resource use.

## Requirements

✅ Namespace

✅ Deployment

✅ ReplicaSet

✅ ConfigMap

✅ Secret

✅ Service

✅ Ingress

✅ Resource Limits

✅ Health Probes

✅ Scheduling Constraints

## Deliverables

Verify:

```powershell
kubectl get all -n lab
```

Output should include:

- 3 NGINX replicas
- Service
- Ingress
- ConfigMap
- Secret

## Bonus Tasks

1. Upgrade the NGINX version.
2. Roll back the deployment.
3. Scale to 10 replicas.
4. Simulate node failure.
5. Deploy a second application.
6. Route traffic to both applications using Ingress.
7. Add resource quotas to the namespace.
8. Use a PersistentVolume and PersistentVolumeClaim.

---

# Expected Outcome

After completing these 12 labs, you will have practical experience with:

- Pods
- ReplicaSets
- Deployments
- Services
- ConfigMaps
- Secrets
- Volumes
- Ingress
- Resource Management
- Health Probes
- Node Selection and Manual Scheduling
- Taints and Tolerations
- Node and Pod Affinity
- Application Rollouts & Rollbacks
- Kubernetes Troubleshooting

This progression closely mirrors real-world Kubernetes administration and application deployment workflows.