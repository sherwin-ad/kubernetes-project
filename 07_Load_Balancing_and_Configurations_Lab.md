# Load Balancing and Configurations Laboratory

This lab demonstrates how a Kubernetes Service distributes traffic across Deployment replicas and how ConfigMaps provide application settings as environment variables and mounted files.

The examples use a dedicated Namespace so they do not modify workloads in other labs. Run the PowerShell commands from the repository directory. Do not put passwords, tokens, or other sensitive values in a ConfigMap; use a Secret for sensitive data.

## Prerequisites

- A running Kubernetes cluster
- `kubectl` configured for that cluster
- Minikube, if you want to test access from your host through a NodePort

Check that the cluster is available:

```powershell
kubectl cluster-info
kubectl get nodes
```

## Part 1: Load balance traffic across replicas

### 1. Create a lab Namespace

```powershell
kubectl create namespace lb-config-lab
```

### 2. Create a Deployment with identifiable replicas

Create `lb-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lb-demo
  namespace: lb-config-lab
spec:
  replicas: 3
  selector:
    matchLabels:
      app: lb-demo
  template:
    metadata:
      labels:
        app: lb-demo
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          command:
            - /bin/sh
            - -c
          args:
            - |
              echo "Response from $(hostname)" > /usr/share/nginx/html/index.html
              exec nginx -g 'daemon off;'
          ports:
            - name: http
              containerPort: 80
```

Apply it and wait until all three replicas are ready:

```powershell
kubectl apply -f lb-deployment.yaml
kubectl rollout status deployment/lb-demo -n lb-config-lab
kubectl get pods -n lb-config-lab -l app=lb-demo -o wide
```

Each Pod writes its own hostname to its web page. This makes it possible to observe which replica answers each request.

### 3. Create a ClusterIP Service

Create `lb-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: lb-demo
  namespace: lb-config-lab
spec:
  type: ClusterIP
  selector:
    app: lb-demo
  ports:
    - name: http
      port: 80
      targetPort: http
      protocol: TCP
```

Apply the Service and check that it has three ready endpoints:

```powershell
kubectl apply -f lb-service.yaml
kubectl get service lb-demo -n lb-config-lab -o wide
kubectl get endpoints lb-demo -n lb-config-lab
```

The Service selector must match the Deployment's Pod labels (`app: lb-demo`). The Service provides a stable address and routes connections to ready matching Pods.

### 4. Send requests through the Service

Start a temporary client Pod:

```powershell
kubectl run lb-client -n lb-config-lab `
  --image=busybox:1.36 --restart=Never `
  --command -- sh -c "sleep 3600"
kubectl wait -n lb-config-lab --for=condition=Ready pod/lb-client --timeout=90s
```

Make several separate HTTP requests through the Service:

```powershell
kubectl exec -n lb-config-lab lb-client -- sh -c 'i=1; while [ "$i" -le 12 ]; do wget -qO- -T 5 http://lb-demo/; i=$((i + 1)); done'
```

The responses show the hostnames of the Pods that answered. You will usually see more than one hostname, demonstrating that connections are distributed across the ready replicas, though a Service does not guarantee an equal number of requests per Pod. Kubernetes Services balance connections, not individual HTTP requests within a single persistent connection; the loop starts a new `wget` connection for each request.

The Service is also discoverable by DNS. Query its short name from the client Pod:

```powershell
kubectl exec -n lb-config-lab lb-client -- nslookup lb-demo
```

The DNS answer should contain the ClusterIP shown by `kubectl get service`. Clients in the same Namespace can use `lb-demo`; clients in another Namespace can use `lb-demo.lb-config-lab` or the fully qualified name `lb-demo.lb-config-lab.svc.cluster.local`.

Inspect the endpoints and Pod labels if traffic does not reach the replicas:

```powershell
kubectl get pods -n lb-config-lab --show-labels
kubectl get endpoints lb-demo -n lb-config-lab
kubectl describe service lb-demo -n lb-config-lab
```

An empty endpoint list usually means no ready Pods match the Service selector.

### 5. Optionally expose the Service through NodePort

Create a second Service using the same Pod selector:

```powershell
kubectl expose deployment lb-demo -n lb-config-lab `
  --name=lb-demo-nodeport --type=NodePort --port=80 --target-port=80
kubectl get service lb-demo-nodeport -n lb-config-lab
```

On Minikube, get a host-accessible URL:

```powershell
minikube service lb-demo-nodeport -n lb-config-lab --url
```

Open the printed URL in a browser or request it with `curl.exe`. Depending on the Minikube driver, the command may keep running to provide a tunnel; leave that terminal open while testing. A NodePort exposes a port on cluster nodes. In production, external traffic is commonly routed through a load balancer to a Service.

## Part 2: Configure an application with ConfigMaps

### 6. Create a ConfigMap from a YAML manifest

Create `app-settings.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-settings
  namespace: lb-config-lab
data:
  APP_ENV: development
  LOG_LEVEL: info
  WELCOME_MESSAGE: "Hello from a ConfigMap"
```

Apply and inspect the ConfigMap:

```powershell
kubectl apply -f app-settings.yaml
kubectl get configmap app-settings -n lb-config-lab
kubectl describe configmap app-settings -n lb-config-lab
kubectl get configmap app-settings -n lb-config-lab -o yaml
```

The `data` section stores string key-value pairs. A ConfigMap keeps non-sensitive configuration separate from the container image and Pod specification.

### 7. Create a ConfigMap from files and a directory

Create a directory and two sample configuration files:

```powershell
New-Item -ItemType Directory -Force -Path .\site-config | Out-Null
Set-Content -Path .\site-config\app.properties -Value "theme=light`nfeatureX=true"
Set-Content -Path .\site-config\notice.txt -Value "Configuration mounted from a ConfigMap."
```

Create `site-files` from every file in the directory:

```powershell
kubectl create configmap site-files -n lb-config-lab `
  --from-file=.\site-config `
  --dry-run=client -o yaml | kubectl apply -f -
```

Each filename becomes a ConfigMap key. Inspect the result:

```powershell
kubectl get configmap site-files -n lb-config-lab -o yaml
```

To select individual files or specify the key name explicitly, use `--from-file=<key>=<path>` instead:

```powershell
kubectl create configmap one-file-example -n lb-config-lab `
  --from-file=app.properties=.\site-config\app.properties
kubectl get configmap one-file-example -n lb-config-lab -o yaml
```

### 8. Inject ConfigMap values as environment variables and files

Create `config-demo.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: config-demo
  namespace: lb-config-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: config-demo
  template:
    metadata:
      labels:
        app: config-demo
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          envFrom:
            - configMapRef:
                name: app-settings
          volumeMounts:
            - name: site-files
              mountPath: /usr/share/nginx/html/config
              readOnly: true
      volumes:
        - name: site-files
          configMap:
            name: site-files
```

Apply the Deployment and wait for its Pod to become ready:

```powershell
kubectl apply -f config-demo.yaml
kubectl rollout status deployment/config-demo -n lb-config-lab
kubectl get pods -n lb-config-lab -l app=config-demo
```

Find the Pod name and check the injected environment variables:

```powershell
$pod = kubectl get pods -n lb-config-lab -l app=config-demo -o jsonpath="{.items[0].metadata.name}"
kubectl exec -n lb-config-lab $pod -- printenv APP_ENV
kubectl exec -n lb-config-lab $pod -- printenv LOG_LEVEL
kubectl exec -n lb-config-lab $pod -- printenv WELCOME_MESSAGE
```

The mounted ConfigMap entries appear as files under `/usr/share/nginx/html/config`:

```powershell
kubectl exec -n lb-config-lab $pod -- ls -l /usr/share/nginx/html/config
kubectl exec -n lb-config-lab $pod -- cat /usr/share/nginx/html/config/app.properties
kubectl exec -n lb-config-lab $pod -- cat /usr/share/nginx/html/config/notice.txt
```

Because the directory is under NGINX's document root, the files can also be requested through a Service. Create one and test it from the temporary client:

```powershell
kubectl expose deployment config-demo -n lb-config-lab --name=config-demo --port=80 --target-port=80
kubectl exec -n lb-config-lab lb-client -- wget -qO- -T 5 http://config-demo/config/notice.txt
```

`envFrom` adds each ConfigMap key as an environment variable. A ConfigMap volume exposes keys as files. If you need only selected keys as environment variables, use `env` with `configMapKeyRef`; if you need to rename mounted files, use `items` in the ConfigMap volume.

### 9. Update the ConfigMaps

Change `LOG_LEVEL` and `WELCOME_MESSAGE` in `app-settings.yaml`, then apply the updated manifest:

```powershell
kubectl apply -f app-settings.yaml
```

Environment variables are fixed when a container starts. Restart the Deployment to make the new values available:

```powershell
kubectl rollout restart deployment/config-demo -n lb-config-lab
kubectl rollout status deployment/config-demo -n lb-config-lab
$pod = kubectl get pods -n lb-config-lab -l app=config-demo -o jsonpath="{.items[0].metadata.name}"
kubectl exec -n lb-config-lab $pod -- printenv LOG_LEVEL
kubectl exec -n lb-config-lab $pod -- printenv WELCOME_MESSAGE
```

To update the files in the mounted ConfigMap, edit the files under `site-config` and apply the generated ConfigMap again:

```powershell
Set-Content -Path .\site-config\notice.txt -Value "The mounted ConfigMap was updated."
kubectl create configmap site-files -n lb-config-lab `
  --from-file=.\site-config `
  --dry-run=client -o yaml | kubectl apply -f -
```

ConfigMap volume updates propagate eventually; allow a short time and read the mounted file again:

```powershell
Start-Sleep -Seconds 10
$pod = kubectl get pods -n lb-config-lab -l app=config-demo -o jsonpath="{.items[0].metadata.name}"
kubectl exec -n lb-config-lab $pod -- cat /usr/share/nginx/html/config/notice.txt
```

This Deployment mounts the entire ConfigMap directory. A ConfigMap mounted using `subPath` does not receive automatic updates.

## Cleanup

Delete the Namespace to remove all lab Deployments, Pods, Services, and ConfigMaps:

```powershell
kubectl delete namespace lb-config-lab
```

Remove the files created for the lab from the repository directory:

```powershell
Remove-Item lb-deployment.yaml, lb-service.yaml, app-settings.yaml, config-demo.yaml -ErrorAction SilentlyContinue
Remove-Item .\site-config -Recurse -ErrorAction SilentlyContinue
```

## What you learned

- A Service selects Pods by labels and distributes connections to ready endpoints.
- ClusterIP is for in-cluster access; NodePort exposes a port on each node.
- Kubernetes DNS provides stable Service names for client workloads.
- ConfigMaps can be created from YAML, individual files, or directories.
- ConfigMap values can be injected as environment variables or mounted as files.
- Environment variable changes require restarting the container; mounted ConfigMap files update eventually unless mounted with `subPath`.

## References

- [Load Balancing Service](https://www.geeksforgeeks.org/devops/kubernetes-load-balancing-service/)
- [ConfigMap](https://www.geeksforgeeks.org/devops/kubernetes-configmap/)
- [Create Config Map From Files](https://www.geeksforgeeks.org/cloud-computing/kubernetes-create-config-map-from-files/)
- [Create ConfigMap from YAML](https://www.geeksforgeeks.org/devops/kubernetes-create-configmap-from-yaml-file/)
- [ConfigMap from Directories](https://www.geeksforgeeks.org/devops/kubernetes-config-map-from-directory/)
- [Injecting ConfigMap as Files](https://www.geeksforgeeks.org/devops/kubernetes-injecting-configmap-as-files/)
- [Injecting ConfigMap in Pods](https://www.geeksforgeeks.org/devops/kubernetes-injecting-configmap-in-pods/)
- [Kubernetes Resource Model (KRM) and How to Make Use of YAML?](https://www.geeksforgeeks.org/linux-unix/kubernetes-resource-model-krm-and-how-to-make-use-of-yaml/)
