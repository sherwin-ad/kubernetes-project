# Real-World Use Cases and Projects Laboratory

This lab turns Kubernetes concepts into three practical projects:

1. Deploy and operate a small web application.
2. Run a private Gitea Git server for local learning.
3. Configure a Java application for temporary, private remote debugging.

The examples use a working Kubernetes cluster and Windows PowerShell. Use a disposable local cluster such as Minikube for practice. The Gitea and Java debugging sections are learning exercises, not production deployment guides.

## Learning goals

- Deploy an application with a ConfigMap, Deployment, Service, and health probes
- Inspect rollout, recovery, and application logs
- Install Gitea using its Helm chart and access it locally
- Understand persistent storage and sensitive configuration in a self-hosted service
- Debug a Java Pod only through a local `kubectl port-forward`

## Prerequisites

Check cluster access and available tools:

```powershell
kubectl cluster-info
kubectl get nodes
helm version
```

Start Minikube if using it:

```powershell
minikube start
```

## Project 1: Deploy and operate a small web application

This project uses NGINX as a simple application container, mounts a ConfigMap as the site page, and configures a Deployment and ClusterIP Service.

### 1. Create a Namespace

```powershell
kubectl create namespace realworld-app
```

### 2. Create the application configuration

Create `realworld-app.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-content
  namespace: realworld-app
data:
  index.html: |
    <!doctype html>
    <html>
      <head><title>Kubernetes Demo</title></head>
      <body>
        <h1>Deployed on Kubernetes</h1>
        <p>This page is served by an NGINX Deployment.</p>
      </body>
    </html>
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: realworld-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - name: http
              containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 2
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 5
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
          volumeMounts:
            - name: web-content
              mountPath: /usr/share/nginx/html/index.html
              subPath: index.html
              readOnly: true
      volumes:
        - name: web-content
          configMap:
            name: web-content
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: realworld-app
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: http
```

The Deployment manages two replicas. Readiness controls whether a Pod is included in Service endpoints; liveness restarts a container after repeated health-check failures. Requests help the scheduler place Pods, while limits cap container resource usage.

### 3. Apply and verify

```powershell
kubectl apply -f realworld-app.yaml
kubectl rollout status deployment/web -n realworld-app
kubectl get pods,service -n realworld-app -o wide
kubectl get endpoints web -n realworld-app
```

### 4. Access the Service locally

In one PowerShell window, forward a local port to the ClusterIP Service:

```powershell
kubectl port-forward -n realworld-app service/web 8080:80
```

In another PowerShell window, request the application:

```powershell
curl.exe http://127.0.0.1:8080/
```

Stop the port-forward with `Ctrl+C` when finished. It is local to the computer running `kubectl` and does not create an externally accessible Service.

### 5. Observe self-healing and a rollout

Delete one managed Pod and watch the Deployment replace it:

```powershell
kubectl get pods -n realworld-app -l app=web
kubectl delete pod <pod-name> -n realworld-app
kubectl get pods -n realworld-app -l app=web -w
```

Replace `<pod-name>` with one of the listed Pods. Press `Ctrl+C` after a replacement is ready. Then inspect Deployment status and events:

```powershell
kubectl describe deployment web -n realworld-app
kubectl get events -n realworld-app --sort-by=.metadata.creationTimestamp
```

To change the page, edit `index.html` in `realworld-app.yaml` and reapply the ConfigMap:

```powershell
kubectl apply -f realworld-app.yaml
```

Because the ConfigMap is mounted with `subPath`, its change is not projected into existing containers automatically. Restart the Deployment to apply the updated page:

```powershell
kubectl rollout restart deployment/web -n realworld-app
kubectl rollout status deployment/web -n realworld-app
```

## Project 2: Run a private Gitea Git server locally

Gitea is a self-hosted Git service. This exercise installs its Helm chart into a dedicated Namespace and accesses it only through a local port-forward.

> **Use only for local learning.** Do not expose this instance to the public Internet or use it for important repositories. A production Git service needs reviewed authentication, TLS, backups, storage, upgrades, and access controls.

### 1. Check storage availability and add the chart repository

```powershell
kubectl get storageclass
helm repo add gitea-charts https://dl.gitea.com/charts/
helm repo update
helm search repo gitea-charts/gitea
```

Review the available chart settings before installing:

```powershell
helm show values gitea-charts/gitea
```

The chart's persistence configuration and storage class requirements may change between chart versions. If the cluster has no default StorageClass, configure a suitable class according to the chart values before installation.

### 2. Install Gitea

Install the chart into its own Namespace:

```powershell
kubectl create namespace gitea-lab
helm install gitea gitea-charts/gitea -n gitea-lab
```

Wait for the chart's Pods to become ready and inspect the created resources:

```powershell
kubectl wait -n gitea-lab --for=condition=Ready pod --all --timeout=300s
kubectl get pods,services,pvc -n gitea-lab
kubectl get events -n gitea-lab --sort-by=.metadata.creationTimestamp
```

If a Pod remains `Pending`, inspect its description and PVC. A missing StorageClass or insufficient local disk capacity can prevent startup:

```powershell
kubectl describe pods -n gitea-lab
kubectl describe pvc -n gitea-lab
```

### 3. Access Gitea using a local port-forward

Inspect the chart-created Services and identify the HTTP Service and port:

```powershell
kubectl get services -n gitea-lab
```

Use the Service name and HTTP port shown by that output. For example, if the Service is named `gitea-http` and exposes port `3000`, run:

```powershell
kubectl port-forward -n gitea-lab service/gitea-http 3000:3000
```

Leave that PowerShell window running and open `http://127.0.0.1:3000` in a browser. If the chart reports a different Service name or port, substitute the values shown by `kubectl get services`.

Complete the Gitea initial setup using disposable lab values. Do not reuse personal or production passwords. Keep the port-forward running only while you are using the instance.

### 4. Clean up Gitea

Remove the Helm release and Namespace:

```powershell
helm uninstall gitea -n gitea-lab
kubectl delete namespace gitea-lab
```

Deleting PVCs can delete the backing data depending on the reclaim policy. Confirm that repositories and all other data are disposable before cleanup.

## Project 3: Temporarily debug a Java application

The Java Debug Wire Protocol (JDWP) can grant powerful control over a running JVM. Treat an enabled debug port as privileged access: do not expose it through a public Service, NodePort, LoadBalancer, or Ingress. Enable it only in a development environment and use `kubectl port-forward`.

### 1. Prepare a debug-enabled application image

Build or configure your own Java application image so that the JVM starts with JDWP enabled. For Java 9 and later, a typical development-only option is:

```text
-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005
```

`address=*:5005` binds the debug listener to the Pod network interface so `kubectl port-forward` can reach it. This listener has no authentication; never make it publicly reachable. Ensure the application image includes the Java application and that its startup command uses this option.

### 2. Deploy the application without a debug Service

Create `java-debug.yaml`, replacing `your-registry/java-app:dev` with your own development image:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-debug
  namespace: realworld-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: java-debug
  template:
    metadata:
      labels:
        app: java-debug
    spec:
      containers:
        - name: java-app
          image: your-registry/java-app:dev
          ports:
            - name: http
              containerPort: 8080
            - name: jdwp
              containerPort: 5005
```

Apply and check the Pod:

```powershell
kubectl apply -f java-debug.yaml
kubectl get pods -n realworld-app -l app=java-debug -o wide
kubectl describe pods -n realworld-app -l app=java-debug
```

This example deliberately does not define a Service for port `5005`. The `containerPort` documents the port but does not publish it outside the Pod.

### 3. Forward the debug port only to localhost

Once the Java Pod is running, get its name:

```powershell
$javaPod = kubectl get pods -n realworld-app -l app=java-debug -o jsonpath="{.items[0].metadata.name}"
```

Bind the local listener to loopback and forward to the Pod:

```powershell
kubectl port-forward --address 127.0.0.1 -n realworld-app pod/$javaPod 5005:5005
```

Configure the IDE's remote debugger to connect to `localhost:5005`. Keep the terminal and port-forward available only while debugging; stop it with `Ctrl+C` immediately afterward.

`kubectl port-forward` access is controlled by Kubernetes authorization for port-forward operations. Restrict cluster credentials and do not share them with untrusted users.

### 4. Disable debugging

After debugging, remove the debug workload or update its image/startup configuration so JDWP is disabled:

```powershell
kubectl delete deployment java-debug -n realworld-app
```

Do not leave a debug listener running in a production workload. Debugging can expose application state and permit execution inside the JVM.

## Cleanup

Remove Project 1 resources and any remaining Java debugging resources:

```powershell
kubectl delete namespace realworld-app
Remove-Item realworld-app.yaml, java-debug.yaml -ErrorAction SilentlyContinue
```

## Key takeaways

- Deployments, Services, probes, and ConfigMaps combine to provide a manageable application lifecycle.
- Self-hosted services such as Gitea need persistent storage, controlled access, upgrades, and backups.
- Helm packages Kubernetes applications, but chart defaults and storage behavior must be inspected.
- JDWP is privileged and unauthenticated; do not expose it publicly. Use a short-lived localhost-only port-forward in development.
- Deleting a Namespace may delete PVCs and persistent data; verify data retention before cleanup.

## References

- [Deploying Application Using Kubernetes](https://www.geeksforgeeks.org/devops/deploying-application-using-kubernetes-full-project-tutorial/)
- [Installing Private Git Server on K8s Cluster with Gitea and AKS](https://www.geeksforgeeks.org/git/installing-private-git-server-on-k8s-cluster-with-gitea-and-aks/)
- [Enable Remote Debugging For Java Application Deployed in Kubernetes Environment](https://www.geeksforgeeks.org/java/enable-remote-debugging-for-java-application-deployed-in-kubernetes-environment/)
