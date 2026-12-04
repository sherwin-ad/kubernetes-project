# Working with Kubectl Laboratory

This lab practices the everyday `kubectl` workflow: inspect a cluster, create and examine resources, apply declarative YAML, update workloads, troubleshoot Pods, and delete resources safely.

The lab uses a dedicated Namespace named `kubectl-lab`. Commands are written for PowerShell and assume `kubectl` is installed and configured for a running cluster.

## Prerequisites

Verify that `kubectl` can connect to the cluster:

```powershell
kubectl version --client
kubectl cluster-info
kubectl get nodes
```

`kubectl` uses the current context from its kubeconfig. Check which context is active:

```powershell
kubectl config current-context
kubectl config get-contexts
```

## 1. Discover resources and command help

List Namespaces and common resources:

```powershell
kubectl get namespaces
kubectl get pods --all-namespaces
kubectl get deployments,services -A
```

Ask `kubectl` for help instead of guessing command options:

```powershell
kubectl help
kubectl get --help
kubectl create deployment --help
kubectl apply --help
kubectl delete --help
```

`kubectl get` gives a concise view of resource state. Add `-o wide` for additional columns or `-o yaml` to inspect the full object:

```powershell
kubectl get nodes -o wide
kubectl get pods -A -o wide
```

## 2. Create an isolated Namespace

Create a Namespace for the lab:

```powershell
kubectl create namespace kubectl-lab
```

The examples specify `-n kubectl-lab` explicitly so they do not depend on or change the current context's default Namespace.

## 3. Create resources imperatively

Imperative commands create or change a resource directly:

```powershell
kubectl create deployment quick-web -n kubectl-lab --image=nginx:1.27 --replicas=2
kubectl expose deployment quick-web -n kubectl-lab --name=quick-web --type=ClusterIP --port=80
```

Wait for the Deployment and inspect the created resources:

```powershell
kubectl rollout status deployment/quick-web -n kubectl-lab
kubectl get deployments,pods,services -n kubectl-lab -o wide
kubectl get endpoints quick-web -n kubectl-lab
```

The Deployment manages two Pods. The Service selects the Deployment's Pods and provides a stable in-cluster address. The Service should have ready endpoints once its Pods pass readiness checks.

## 4. Inspect and troubleshoot resources

Use `describe` for detailed status, configuration, and recent events:

```powershell
kubectl describe deployment quick-web -n kubectl-lab
kubectl describe service quick-web -n kubectl-lab
kubectl get pods -n kubectl-lab -o wide
```

Choose a Pod name from `kubectl get pods` and inspect it:

```powershell
kubectl describe pod <pod-name> -n kubectl-lab
kubectl logs <pod-name> -n kubectl-lab
```

If a container has restarted, retrieve its previous instance's logs with:

```powershell
kubectl logs <pod-name> -n kubectl-lab --previous
```

If a Pod has multiple containers, select one with `-c <container-name>`.

Run a command inside a container:

```powershell
kubectl exec deployment/quick-web -n kubectl-lab -- nginx -v
```

For an interactive shell, use `-it` and a shell available in the image:

```powershell
kubectl exec -it deployment/quick-web -n kubectl-lab -- /bin/sh
```

Exit the shell with `exit`. Minimal images may not contain a shell or diagnostic tools; use `kubectl describe`, logs, and a temporary diagnostic Pod instead.

## 5. Generate YAML without creating a resource

Use client-side dry run to preview a manifest for an imperative command:

```powershell
kubectl create deployment generated-web -n kubectl-lab `
  --image=nginx:1.27 --replicas=2 `
  --dry-run=client -o yaml
```

Because `--dry-run=client` is set, this prints YAML but does not create the Deployment. Compare with:

```powershell
kubectl get deployment generated-web -n kubectl-lab
```

The command should report that the Deployment does not exist. You can apply generated YAML directly without creating a file:

```powershell
kubectl create deployment generated-web -n kubectl-lab `
  --image=nginx:1.27 --replicas=2 `
  --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout status deployment/generated-web -n kubectl-lab
```

`kubectl apply -f -` reads the YAML from standard input. This combines imperative manifest generation with declarative resource management.

## 6. Create resources from a YAML manifest

Create `kubectl-lab.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: manifest-web
  namespace: kubectl-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: manifest-web
  template:
    metadata:
      labels:
        app: manifest-web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - name: http
              containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: manifest-web
  namespace: kubectl-lab
spec:
  type: ClusterIP
  selector:
    app: manifest-web
  ports:
    - name: http
      port: 80
      targetPort: http
```

Preview the resources that would be created:

```powershell
kubectl apply --dry-run=client -f kubectl-lab.yaml
```

Apply the manifest and verify the rollout:

```powershell
kubectl apply -f kubectl-lab.yaml
kubectl rollout status deployment/manifest-web -n kubectl-lab
kubectl get deployment,service -n kubectl-lab
kubectl get pods -n kubectl-lab -l app=manifest-web
kubectl get endpoints manifest-web -n kubectl-lab
```

`kubectl apply` creates the objects if they do not exist. If an object already exists, it updates the fields managed by the manifest to match the declared configuration.

## 7. Update a resource declaratively

Edit `kubectl-lab.yaml` and change the Deployment's `replicas` from `2` to `3`. Apply the file again:

```powershell
kubectl apply -f kubectl-lab.yaml
kubectl rollout status deployment/manifest-web -n kubectl-lab
kubectl get deployment manifest-web -n kubectl-lab
kubectl get pods -n kubectl-lab -l app=manifest-web
```

The Deployment controller creates an additional Pod to match the desired replica count. The Service continues selecting Pods by their labels; the manifest does not need to list individual Pod names.

Compare this with an imperative update:

```powershell
kubectl scale deployment/quick-web -n kubectl-lab --replicas=3
kubectl get deployment quick-web -n kubectl-lab
```

An imperative scale changes the live object immediately. If a later `kubectl apply` uses a manifest that declares a different replica count, the manifest's desired value takes precedence.

## 8. Delete resources safely

First preview which objects are declared in the manifest:

```powershell
kubectl delete --dry-run=client -f kubectl-lab.yaml
```

Delete the manifest-managed objects:

```powershell
kubectl delete -f kubectl-lab.yaml
kubectl get deployment,service,pods -n kubectl-lab
```

Delete the imperative and generated resources by name:

```powershell
kubectl delete service quick-web -n kubectl-lab
kubectl delete deployment quick-web generated-web -n kubectl-lab
kubectl get all -n kubectl-lab
```

Use `--ignore-not-found` when a cleanup command should succeed whether or not a named object still exists:

```powershell
kubectl delete deployment quick-web -n kubectl-lab --ignore-not-found
```

Deleting a Deployment also removes the Pods it manages. Avoid deleting resources in `default` or another shared Namespace unless you have confirmed they are safe to remove.

## 9. Clean up the lab

Confirm the lab Namespace contains no resources, then remove it:

```powershell
kubectl get all -n kubectl-lab
kubectl delete namespace kubectl-lab
```

Remove the manifest created for this exercise from the repository directory:

```powershell
Remove-Item kubectl-lab.yaml -ErrorAction SilentlyContinue
```

## Key takeaways

- `get` lists resources; `describe` explains their configuration, status, and events.
- `logs` and `exec` help inspect container output and runtime behavior.
- Imperative commands such as `create`, `expose`, and `scale` make direct changes.
- `--dry-run=client -o yaml` previews or generates manifests without first creating the object.
- `apply -f` is a repeatable declarative workflow for creating and updating resources.
- `delete -f` removes objects declared in a manifest; `delete <kind> <name>` removes named objects.
- Namespaces scope resource names and reduce the chance of changing unrelated lab workloads.

## References

- [Kubectl](https://www.geeksforgeeks.org/devops/kubernetes-kubectl/)
- [Kubectl Commands](https://www.geeksforgeeks.org/devops/kubernetes-kubectl-commands/)
- [Kubectl Delete](https://www.geeksforgeeks.org/devops/kubernetes-kubectl-delete/)
- [Kubectl Create and Kubectl Apply](https://www.geeksforgeeks.org/devops/kubernetes-kubectl-create-and-kubectl-apply/)
