# Advanced Kubernetes Laboratory

This lab explores techniques for managing more complex workloads: Kubernetes API discovery, Deployment strategies, static Pods, the sidecar pattern, probes, StatefulSets, and ResourceQuotas.

Most exercises use a dedicated `advanced-lab` Namespace. The static Pod exercise is optional and requires a local Kind cluster and Docker access to its control-plane container. The StatefulSet exercise requires a StorageClass that can dynamically provision PersistentVolumes.

## Learning goals

- Discover Kubernetes API resources and inspect object schemas
- Compare rolling updates, recreate, blue/green, and canary approaches
- Recognize static Pods and their mirror Pods
- Run a sidecar container that shares application log files
- Configure startup, readiness, and liveness probes
- Use a StatefulSet with stable network identity and per-replica storage
- Apply a ResourceQuota and observe admission behavior

## Prerequisites

Check cluster access, node state, and available storage classes:

```powershell
kubectl cluster-info
kubectl get nodes
kubectl get storageclass
```

For the optional static Pod exercise, also check that Kind and Docker are installed:

```powershell
kind version
docker version
```

## 1. Discover the Kubernetes API

Kubernetes objects are submitted to the API server. `kubectl` discovers supported resource kinds and their API groups from the server:

```powershell
kubectl api-versions
kubectl api-resources
kubectl api-resources --namespaced=true
kubectl api-resources --namespaced=false
```

Inspect the schema for a Pod and a Deployment:

```powershell
kubectl explain pod
kubectl explain pod.spec.containers
kubectl explain deployment.spec.strategy
```

`kubectl explain` is useful when authoring manifests because it reports the fields supported by the API server version you are connected to. An API resource's `KIND` is the kind used in YAML; its `NAME` is the command-line plural or short name.

Create a Namespace for the lab:

```powershell
kubectl create namespace advanced-lab
```

## 2. Compare Deployment strategies

A Deployment manages ReplicaSets and Pods. Its update strategy controls how existing Pods are replaced when the Pod template changes.

### Rolling update

Create `rolling-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rolling-web
  namespace: advanced-lab
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: rolling-web
  template:
    metadata:
      labels:
        app: rolling-web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Apply and update the image:

```powershell
kubectl apply -f rolling-deployment.yaml
kubectl rollout status deployment/rolling-web -n advanced-lab
kubectl set image deployment/rolling-web -n advanced-lab nginx=nginx:1.28
kubectl rollout status deployment/rolling-web -n advanced-lab
kubectl get replicasets,pods -n advanced-lab -l app=rolling-web
kubectl rollout history deployment/rolling-web -n advanced-lab
```

`maxSurge` limits how many extra Pods can be created above the desired replica count during an update. `maxUnavailable` limits how many Pods may be unavailable during that update. A rolling update gradually replaces old Pods while preserving service capacity where possible.

Roll back the image change:

```powershell
kubectl rollout undo deployment/rolling-web -n advanced-lab
kubectl rollout status deployment/rolling-web -n advanced-lab
```

### Recreate strategy

Create `recreate-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: recreate-web
  namespace: advanced-lab
spec:
  replicas: 2
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: recreate-web
  template:
    metadata:
      labels:
        app: recreate-web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Apply it and change the image:

```powershell
kubectl apply -f recreate-deployment.yaml
kubectl rollout status deployment/recreate-web -n advanced-lab
kubectl set image deployment/recreate-web -n advanced-lab nginx=nginx:1.28
kubectl rollout status deployment/recreate-web -n advanced-lab
kubectl get pods -n advanced-lab -l app=recreate-web
```

With `Recreate`, Kubernetes terminates the old Pods before creating the replacement Pods. This can cause downtime, so it is appropriate only when overlapping old and new versions is unsafe or otherwise unsuitable.

### Blue/green using Services

Blue/green deployments run two versions side by side and direct traffic to one version by changing the Service selector. Create `blue-green.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: color-blue
  namespace: advanced-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: color-demo
      version: blue
  template:
    metadata:
      labels:
        app: color-demo
        version: blue
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: color-green
  namespace: advanced-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: color-demo
      version: green
  template:
    metadata:
      labels:
        app: color-demo
        version: green
    spec:
      containers:
        - name: nginx
          image: nginx:1.28
---
apiVersion: v1
kind: Service
metadata:
  name: color-demo
  namespace: advanced-lab
spec:
  selector:
    app: color-demo
    version: blue
  ports:
    - port: 80
      targetPort: 80
```

Apply both Deployments and the Service:

```powershell
kubectl apply -f blue-green.yaml
kubectl rollout status deployment/color-blue -n advanced-lab
kubectl rollout status deployment/color-green -n advanced-lab
kubectl get endpoints color-demo -n advanced-lab
```

Initially the Service selects only the blue Pods. Switch traffic to green:

```powershell
kubectl patch service color-demo -n advanced-lab `
  -p '{"spec":{"selector":{"app":"color-demo","version":"green"}}}'
kubectl get endpoints color-demo -n advanced-lab
```

The endpoints should now be the green Pod IPs. Roll back by switching the selector back to `version=blue`. A Service selector switch is fast, but existing connections may be affected and rollout validation should be performed before routing all traffic.

### Canary using two Deployments

A canary runs a smaller number of new-version replicas alongside stable replicas. Create `canary.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: canary-stable
  namespace: advanced-lab
spec:
  replicas: 3
  selector:
    matchLabels:
      app: canary-demo
      version: stable
  template:
    metadata:
      labels:
        app: canary-demo
        version: stable
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: canary-test
  namespace: advanced-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: canary-demo
      version: canary
  template:
    metadata:
      labels:
        app: canary-demo
        version: canary
    spec:
      containers:
        - name: nginx
          image: nginx:1.28
---
apiVersion: v1
kind: Service
metadata:
  name: canary-demo
  namespace: advanced-lab
spec:
  selector:
    app: canary-demo
  ports:
    - port: 80
      targetPort: 80
```

Apply and inspect the combined endpoints:

```powershell
kubectl apply -f canary.yaml
kubectl rollout status deployment/canary-stable -n advanced-lab
kubectl rollout status deployment/canary-test -n advanced-lab
kubectl get endpoints canary-demo -n advanced-lab
```

Both versions match the Service selector, so both versions are eligible to receive connections. The replica ratio is not an exact traffic percentage: Service-level connection distribution is not a weighted canary mechanism and depends on connections and client behavior. Use an Ingress controller or service mesh with weighted routing for controlled traffic percentages.

## 3. Observe static Pods (optional, Kind only)

Static Pods are managed directly by the kubelet on a node from a local manifest file, rather than being created by a Deployment or another API controller. The API server may show a mirror Pod for observation, but that mirror object does not manage the static Pod.

This exercise writes a manifest into a Kind node container. It requires Docker access and the `scheduling-lab` Kind cluster created in [Kubernetes_Scheduling_Lab.md](./Kubernetes_Scheduling_Lab.md). Do not run it against a production node or an unfamiliar cluster.

Confirm the Kind control-plane container exists:

```powershell
kind get nodes --name scheduling-lab
docker ps --filter "name=scheduling-lab-control-plane"
```

Create `static-web.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: static-web
  namespace: kube-system
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

Copy the manifest to the kubelet's static Pod directory inside the Kind control-plane node:

```powershell
Get-Content .\static-web.yaml -Raw |
  docker exec -i scheduling-lab-control-plane sh -c "cat > /etc/kubernetes/manifests/static-web.yaml"
```

Inspect the mirror Pod:

```powershell
kubectl get pods -n kube-system -o wide | Select-String "static-web"
kubectl describe pod static-web-scheduling-lab-control-plane -n kube-system
```

The mirror Pod name includes the node name. The kubelet watches `/etc/kubernetes/manifests` in the node container and starts the static Pod from the file.

Remove the manifest from the node to stop the static Pod:

```powershell
docker exec scheduling-lab-control-plane rm -f /etc/kubernetes/manifests/static-web.yaml
kubectl get pods -n kube-system -o wide | Select-String "static-web"
```

The mirror Pod should disappear after the kubelet notices the removed file. Do not try to manage the static Pod by deleting its mirror Pod; remove or change its local manifest instead.

## 4. Use the sidecar logging pattern

A sidecar is a helper container in the same Pod as an application container. Containers can share a volume while keeping separate processes. In this example, one container writes a log file and another tails it to standard output.

Create `sidecar-logging.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-logging
  namespace: advanced-lab
spec:
  containers:
    - name: app
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          i=1
          while true; do
            echo "$(date -u) application log line $i" >> /var/log/app/application.log
            i=$((i + 1))
            sleep 5
          done
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/app
    - name: log-sidecar
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          touch /var/log/app/application.log
          tail -n 10 -F /var/log/app/application.log
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/app
          readOnly: true
  volumes:
    - name: shared-logs
      emptyDir: {}
```

Apply it and inspect the sidecar's logs:

```powershell
kubectl apply -f sidecar-logging.yaml
kubectl wait -n advanced-lab --for=condition=Ready pod/sidecar-logging --timeout=120s
kubectl logs -n advanced-lab sidecar-logging -c log-sidecar
```

The application writes to a file in the shared `emptyDir`; the sidecar reads that file and emits lines to its standard output. `kubectl logs` must select the sidecar container with `-c log-sidecar`. This is a learning example; production logging often uses node-level agents or platform logging services instead.

## 5. Configure startup, readiness, and liveness probes

Create `probe-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: probe-web
  namespace: advanced-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: probe-web
  template:
    metadata:
      labels:
        app: probe-web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          startupProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 2
            failureThreshold: 30
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 10
            failureThreshold: 3
```

Apply the Deployment and inspect probe status:

```powershell
kubectl apply -f probe-deployment.yaml
kubectl rollout status deployment/probe-web -n advanced-lab
kubectl get pods -n advanced-lab -l app=probe-web
kubectl describe pod -l app=probe-web -n advanced-lab
```

Probe meanings:

- **Startup** gives a slow-starting container time to initialize; liveness and readiness checks are held back until startup succeeds.
- **Readiness** controls whether a Pod is considered ready to receive Service traffic. A readiness failure does not restart the container.
- **Liveness** detects a container that is running but cannot recover; repeated failures restart that container.

For a safe readiness test, change the readiness path in `probe-deployment.yaml` from `/` to `/not-ready`, then apply and inspect:

```powershell
kubectl apply -f probe-deployment.yaml
kubectl get pods -n advanced-lab -l app=probe-web
kubectl describe pods -n advanced-lab -l app=probe-web
```

The Pods should remain running but become unready because NGINX returns 404 for that path. Restore `/` in the manifest and reapply:

```powershell
kubectl apply -f probe-deployment.yaml
kubectl rollout status deployment/probe-web -n advanced-lab
kubectl get pods -n advanced-lab -l app=probe-web
```

## 6. Run a StatefulSet with stable identity and storage

A StatefulSet is designed for applications that need stable Pod identities and per-replica storage. Each Pod gets a predictable ordinal name, and a `volumeClaimTemplates` entry creates a separate PVC for each replica.

Check for an available StorageClass:

```powershell
kubectl get storageclass
```

If there is no default StorageClass, edit the manifest below and set `storageClassName` to a class available in your cluster, or use a cluster with a storage provisioner.

Create `stateful-web.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: stateful-web
  namespace: advanced-lab
spec:
  clusterIP: None
  selector:
    app: stateful-web
  ports:
    - name: http
      port: 80
      targetPort: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: stateful-web
  namespace: advanced-lab
spec:
  serviceName: stateful-web
  replicas: 2
  selector:
    matchLabels:
      app: stateful-web
  template:
    metadata:
      labels:
        app: stateful-web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          volumeMounts:
            - name: data
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 1Gi
```

Apply and wait for the StatefulSet:

```powershell
kubectl apply -f stateful-web.yaml
kubectl rollout status statefulset/stateful-web -n advanced-lab
kubectl get pods,pvc -n advanced-lab
kubectl get service stateful-web -n advanced-lab
```

The Pod names should be `stateful-web-0` and `stateful-web-1`, with a distinct PVC for each ordinal. The headless Service (`clusterIP: None`) supports stable DNS identities such as `stateful-web-0.stateful-web.advanced-lab.svc.cluster.local`.

Write a marker to one replica and recreate that Pod:

```powershell
kubectl exec -n advanced-lab stateful-web-0 -- `
  sh -c "echo 'stateful data' > /usr/share/nginx/html/marker.txt"
kubectl delete pod stateful-web-0 -n advanced-lab
kubectl wait -n advanced-lab --for=condition=Ready pod/stateful-web-0 --timeout=120s
kubectl exec -n advanced-lab stateful-web-0 -- `
  cat /usr/share/nginx/html/marker.txt
```

The marker should remain because the replacement Pod mounts the same per-ordinal PVC. PVCs may retain data after the StatefulSet is deleted; inspect and remove them only when their data is no longer needed.

## 7. Apply a ResourceQuota

A ResourceQuota limits aggregate resource consumption in a Namespace. Create `resource-quota.yaml`:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: advanced-lab-quota
  namespace: advanced-lab
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 2Gi
    limits.cpu: "4"
    limits.memory: 4Gi
    pods: "20"
```

Apply and inspect the quota:

```powershell
kubectl apply -f resource-quota.yaml
kubectl describe resourcequota advanced-lab-quota -n advanced-lab
kubectl get resourcequota -n advanced-lab
```

A quota accounts for resources requested by Pods in the Namespace. If quota is configured for CPU or memory requests and limits, workloads must declare the corresponding values. The earlier exercises did not set requests or limits, so the quota may report existing consumption as zero; the StatefulSet or other Pods may also be rejected if the cluster's current capacity or quota is insufficient.

Create `quota-test.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: quota-test
  namespace: advanced-lab
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      resources:
        requests:
          cpu: 100m
          memory: 64Mi
        limits:
          cpu: 250m
          memory: 128Mi
```

Apply and inspect quota usage:

```powershell
kubectl apply -f quota-test.yaml
kubectl get pod quota-test -n advanced-lab
kubectl describe resourcequota advanced-lab-quota -n advanced-lab
```

The test Pod should fit within this quota. A ResourceQuota controls aggregate Namespace consumption; it is different from a per-container limit and does not guarantee that a node has enough capacity to schedule a Pod.

## 8. Clean up

Inspect the lab resources:

```powershell
kubectl get all,pvc,resourcequota -n advanced-lab
```

Delete the Namespace. This removes its Deployments, Pods, Services, quota, and PVC objects:

```powershell
kubectl delete namespace advanced-lab
```

> **Storage warning:** Deleting PVCs may delete their backing data, depending on the StorageClass reclaim policy. Confirm that all StatefulSet data is disposable before deleting the Namespace.

Remove the manifests created in the repository directory:

```powershell
Remove-Item rolling-deployment.yaml, recreate-deployment.yaml, blue-green.yaml, canary.yaml, static-web.yaml, sidecar-logging.yaml, probe-deployment.yaml, stateful-web.yaml, resource-quota.yaml, quota-test.yaml -ErrorAction SilentlyContinue
```

## Key takeaways

- API discovery and `kubectl explain` help validate resources against the active cluster version.
- Rolling updates, recreate, blue/green, and canary approaches have different availability and traffic-control properties.
- Static Pods come from node-local kubelet manifests, not normal workload controllers.
- Sidecars share Pod networking and can share volumes with an application container.
- Startup, readiness, and liveness probes answer different health questions.
- StatefulSets provide ordered identities and per-replica PVCs.
- ResourceQuotas constrain aggregate usage in a Namespace; resource requests and limits remain important at the Pod/container level.

## References

- [API](https://www.geeksforgeeks.org/devops/kubernetes-api/)
- [Deployment Strategies](https://www.geeksforgeeks.org/devops/what-are-the-kubernetes-deployment-stratagies/)
- [Static Pods](https://www.geeksforgeeks.org/devops/careate-static-pod-in-kubernetes/)
- [Container Patterns](https://www.geeksforgeeks.org/devops/kubernetes-sidecar-container-logging/)
- [Probing](https://www.geeksforgeeks.org/devops/how-to-use-kubernetes-liveness-and-readiness-probes/)
- [Statefulsets](https://www.geeksforgeeks.org/devops/how-to-use-kubernetes-statefulsets/)
- [Resource Quotas](https://www.geeksforgeeks.org/devops/managing-cpu-and-memory-resources-in-kubernetes/)
