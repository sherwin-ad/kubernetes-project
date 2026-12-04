# Kubernetes Services and Networking Laboratory

This lab explores how Kubernetes Services provide stable access to changing Pods, how clients discover Services through cluster DNS, and how NetworkPolicies can restrict Pod-to-Pod traffic.

The lab uses a dedicated `networking-lab` Namespace. Examples use Windows PowerShell with a working `kubectl` context. A Minikube cluster is needed only for the optional host-to-NodePort test. NetworkPolicy enforcement depends on the cluster's network plugin (CNI); check the caveat in Part 4 before interpreting the policy test.

## Learning goals

- Understand ClusterIP and NodePort Services
- See how Service selectors and endpoints relate to Pod labels
- Discover Services using Kubernetes DNS
- Apply and test ingress NetworkPolicies
- Recognize that NetworkPolicy enforcement requires CNI support

## Prerequisites

Verify that `kubectl` can reach a cluster:

```powershell
kubectl cluster-info
kubectl get nodes
```

## 1. Create a Namespace and sample application

```powershell
kubectl create namespace networking-lab
kubectl create deployment web -n networking-lab --image=nginx:1.27 --replicas=2
kubectl rollout status deployment/web -n networking-lab
kubectl get pods -n networking-lab -o wide --show-labels
```

Wait until both Pods show `Running` and `READY 1/1`. The Deployment manages the replicas and gives them the label `app=web`.

## 2. Create and compare Services

Create a ClusterIP Service for access from inside the cluster:

```powershell
kubectl expose deployment web -n networking-lab `
  --name=web --type=ClusterIP --port=80 --target-port=80
```

Create a NodePort Service with the same Pod selector:

```powershell
kubectl expose deployment web -n networking-lab `
  --name=web-nodeport --type=NodePort --port=80 --target-port=80
```

Inspect the Services and their endpoints:

```powershell
kubectl get services -n networking-lab -o wide
kubectl get endpoints -n networking-lab
kubectl describe service web -n networking-lab
```

The `web` Service should have type `ClusterIP`; the `web-nodeport` Service should have type `NodePort` and a port mapping such as `80:30xxx/TCP`. Both Services should list the ready NGINX Pod IPs as endpoints.

The selector connects a Service to Pods: `kubectl expose deployment` uses the Deployment's Pod labels. If endpoints are empty, compare the Service selector with the Pod labels and check that the Pods are ready:

```powershell
kubectl get service web -n networking-lab -o yaml
kubectl get pods -n networking-lab --show-labels
kubectl describe pods -n networking-lab
```

## 3. Connect to the ClusterIP Service from a Pod

A ClusterIP is reachable inside the cluster, not directly from an ordinary host network. Start a temporary client Pod:

```powershell
kubectl run net-client -n networking-lab `
  --image=busybox:1.36 --restart=Never `
  --labels="run=net-client" `
  --command -- sh -c "sleep 3600"
kubectl wait -n networking-lab --for=condition=Ready pod/net-client --timeout=90s
```

Request NGINX through the Service name:

```powershell
kubectl exec -n networking-lab net-client -- `
  wget -T 5 -qO- http://web/
```

The response should contain the default NGINX welcome page. The client uses the Service endpoint instead of connecting to an individual Pod IP.

## 4. Discover a Service using Kubernetes DNS

Kubernetes DNS provides a stable name for each Service. Query the short name from the client Pod:

```powershell
kubectl exec -n networking-lab net-client -- nslookup web
```

The DNS answer should contain the ClusterIP shown by `kubectl get service web`. From the same Namespace, clients can use `web`. Across Namespaces, use a qualified name such as:

```text
web.networking-lab
```

The fully qualified Service DNS name is:

```text
web.networking-lab.svc.cluster.local
```

Test it:

```powershell
kubectl exec -n networking-lab net-client -- `
  wget -T 5 -qO- http://web.networking-lab.svc.cluster.local/
```

## 5. Optionally access the NodePort from the host

A NodePort opens a port on each cluster node, but whether a host can reach that port depends on the cluster type and networking driver.

For Minikube, ask Minikube for a host-accessible URL:

```powershell
minikube service web-nodeport -n networking-lab --url
```

Open the printed URL in a browser or request it with `curl.exe`. Depending on the Minikube driver, the command may keep running to provide a tunnel; leave that terminal open while testing and stop it with `Ctrl+C` afterward.

Inspect the allocated node port with:

```powershell
kubectl get service web-nodeport -n networking-lab
```

Do not assume that `http://<node-ip>:<node-port>` is reachable from the host in every local cluster. Kind and other container-based clusters may require explicit host port mappings or a port-forward instead.

## 6. Check NetworkPolicy support before testing

NetworkPolicy support depends on the cluster's CNI. Kubernetes may accept NetworkPolicy objects even when the network plugin does not enforce them. On such clusters, connectivity can continue despite a policy. Treat the next test as an enforcement test only if the cluster CNI supports NetworkPolicy.

Start a second client Pod to compare allowed and disallowed traffic:

```powershell
kubectl run net-outsider -n networking-lab `
  --image=busybox:1.36 --restart=Never `
  --labels="run=net-outsider" `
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

This policy selects every Pod in the Namespace and denies ingress to them unless another policy allows it. Apply it:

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
              run: net-client
      ports:
        - protocol: TCP
          port: 80
```

This allows ingress to `app=web` Pods on TCP port 80 only from Pods in this Namespace labelled `run=net-client` (the label created by `kubectl run net-client`). Apply it and test both clients:

```powershell
kubectl apply -f allow-client-to-web.yaml
kubectl exec -n networking-lab net-client -- `
  wget -T 5 -qO- http://web/
kubectl exec -n networking-lab net-outsider -- `
  wget -T 3 -qO- http://web/
```

On a NetworkPolicy-enforcing CNI, the `net-client` request should succeed and the `net-outsider` request should fail or time out. If both succeed, the CNI may not enforce NetworkPolicy; do not conclude that the policy is effective based solely on the object being accepted by the API server.

NetworkPolicies are additive. The allow policy permits the selected client traffic through the default-deny policy; it does not restrict egress. The two test client Pods are not selected as web Pods.

## 7. Clean up

Delete the Namespace to remove its Deployments, Pods, Services, and NetworkPolicies:

```powershell
kubectl delete namespace networking-lab
```

If you created the policy manifests in the repository directory, remove them:

```powershell
Remove-Item default-deny-ingress.yaml, allow-client-to-web.yaml -ErrorAction SilentlyContinue
```

## Key takeaways

- A Service provides a stable virtual address and selects Pods using labels.
- ClusterIP is intended for in-cluster communication; NodePort exposes a port on cluster nodes.
- Kubernetes DNS lets clients use Service names rather than Pod IP addresses.
- NetworkPolicies describe allowed Pod traffic, but require a supporting CNI for enforcement.
- Verify Service endpoints and Pod readiness when a Service is unreachable.

## References

- [Node Port Service](https://www.geeksforgeeks.org/devops/kubernetes-nodeport-service/)
- [Cluster IP vs Node-Port](https://www.geeksforgeeks.org/devops/kubernetes-cluster-ip-vs-node-port/)
- [Service](https://www.geeksforgeeks.org/devops/kubernetes-services/)
- [Service DNS](https://www.geeksforgeeks.org/devops/kubernetes-service-dns/)
- [Network Policies](https://www.geeksforgeeks.org/devops/how-to-use-kubernetes-network-policies/)
