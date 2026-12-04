# Basics of Kubernetes Laboratory

Kubernetes is a platform for deploying and managing containerized applications across a cluster of computers. Think of it as a ship captain coordinating containers: it keeps track of the desired workload, places Pods on available nodes, and helps recover when a workload fails.

In this lab, you will inspect a local Kubernetes cluster, run an application in a Pod, manage it with a Deployment, and reach it through a Service.

## Learning goals

By the end of the lab, you will be able to explain:

- What a cluster and its nodes are
- Why Kubernetes runs containers inside Pods
- How a Deployment maintains the desired number of Pods
- How a Service provides a stable network endpoint for Pods
- How `kubectl` communicates with the Kubernetes API

## Prerequisites

This lab uses Windows PowerShell with Minikube and `kubectl` installed. Minikube starts a local Kubernetes cluster for learning; production clusters may use different installation and management tools.

Check that the tools are available:

```powershell
minikube version
kubectl version --client
```

## 1. Start and inspect the cluster

Start Minikube:

```powershell
minikube start
```

Check the cluster connection, current context, and nodes:

```powershell
kubectl cluster-info
kubectl config current-context
kubectl get nodes -o wide
```

Wait until the node status is `Ready`. A Kubernetes **cluster** consists of the control plane and one or more **nodes**. The control plane stores and coordinates cluster state; nodes provide the environment where application Pods run. Minikube commonly runs a small cluster locally, sometimes with control-plane and workload components sharing a single node.

List the system Pods to see some components running in the cluster:

```powershell
kubectl get pods -n kube-system
```

The exact components and names vary by Kubernetes version and cluster configuration.

## 2. Run an application in a Pod

A **container** is a running instance of an image. Kubernetes schedules containers inside **Pods**, its smallest deployable units. A Pod can contain one or more closely related containers that share networking and storage; this lab uses one container per Pod.

Create a simple NGINX Pod:

```powershell
kubectl run basics-nginx --image=nginx:1.27 --port=80
kubectl get pods -o wide
```

Wait for it to be ready:

```powershell
kubectl wait --for=condition=Ready pod/basics-nginx --timeout=120s
```

Inspect the Pod's configuration, events, and assigned node:

```powershell
kubectl describe pod basics-nginx
```

The Pod receives an IP address inside the cluster. Pod IPs are not intended to be stable application addresses: a replacement Pod can receive a different IP.

## 3. Manage Pods with a Deployment

A **Deployment** declares the desired state of a replicated application. Its controller creates and manages ReplicaSets, which keep the requested number of Pods running.

Create a Deployment with two replicas:

```powershell
kubectl create deployment basics-web --image=nginx:1.27 --replicas=2
kubectl rollout status deployment/basics-web
kubectl get deployments
kubectl get replicasets
kubectl get pods -l app=basics-web -o wide
```

The label selector `app=basics-web` identifies the Pods managed by this Deployment. Verify that two Pods are ready.

Scale the Deployment to three replicas:

```powershell
kubectl scale deployment/basics-web --replicas=3
kubectl get pods -l app=basics-web
```

Kubernetes compares the actual number of Pods with the requested replica count and creates or removes Pods to converge on the desired state. Delete one managed Pod to observe self-healing:

```powershell
kubectl delete pod <one-basics-web-pod-name>
kubectl get pods -l app=basics-web -w
```

Replace `<one-basics-web-pod-name>` with one of the Pod names from the previous command. Press `Ctrl+C` after a replacement Pod appears. The Deployment continues to maintain three replicas.

## 4. Expose the Deployment with a Service

A **Service** provides a stable virtual IP and DNS name for a group of Pods selected by labels. It forwards connections to ready matching Pods, so clients do not need to track individual Pod IP addresses.

Create a NodePort Service:

```powershell
kubectl expose deployment basics-web --name=basics-web --type=NodePort --port=80 --target-port=80
kubectl get service basics-web
kubectl get endpoints basics-web
```

The endpoints should list the ready Pods selected by the Service. On Minikube, get a URL for access from the host:

```powershell
minikube service basics-web --url
```

Open the printed URL in a browser, or test it with `curl.exe`:

```powershell
curl.exe <url-printed-by-minikube>
```

Replace the placeholder with the URL printed by Minikube. Depending on the Minikube driver, `minikube service --url` may keep running to provide a tunnel; leave that terminal open while testing and stop it with `Ctrl+C` afterward.

The Service selector uses the Deployment's Pod labels. If the Service has no endpoints, inspect the labels and readiness:

```powershell
kubectl get pods -l app=basics-web --show-labels
kubectl describe service basics-web
kubectl get endpoints basics-web
```

## 5. Observe desired state and troubleshooting information

Compare the Deployment's desired and available replicas:

```powershell
kubectl get deployment basics-web
kubectl describe deployment basics-web
kubectl get events --sort-by=.metadata.creationTimestamp
```

The `kubectl` client sends requests to the Kubernetes API server. Controllers observe the declared state and take action to make actual resources match it. Commands such as `get` and `describe` help you inspect that state and diagnose issues.

## 6. Clean up

Delete the Service and Deployment:

```powershell
kubectl delete service basics-web
kubectl delete deployment basics-web
```

Delete the standalone Pod:

```powershell
kubectl delete pod basics-nginx
```

Confirm that the lab resources are gone:

```powershell
kubectl get pods,deployments,services
```

If you started Minikube only for this exercise and no longer need the cluster, stop it:

```powershell
minikube stop
```

Stopping Minikube preserves its cluster data. Use `minikube delete` only when you intend to remove the local cluster and its data.

## Key takeaways

- A **cluster** is managed through the Kubernetes control plane and contains **nodes** that run workloads.
- A **Pod** is the smallest deployable unit and contains one or more containers.
- A **Deployment** manages ReplicaSets and maintains the desired number of Pods.
- A **Service** gives clients a stable endpoint for a changing set of Pod replicas.
- Kubernetes controllers continuously reconcile actual state toward the declared desired state.

## References

- [Introduction to Kubernetes](https://www.geeksforgeeks.org/devops/introduction-to-kubernetes-k8s/)
- [Architecture](https://www.geeksforgeeks.org/devops/kubernetes-architecture/)
- [Installation Methods](https://www.geeksforgeeks.org/devops/install-kubernetes-on-ubuntu/)
- [Installation of Kubernetes on Ubuntu](https://www.geeksforgeeks.org/installation-guide/how-to-install-and-configure-kubernetes-on-ubuntu/)
