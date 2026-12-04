# Kubernetes Storage and Security Laboratory

This lab explores temporary Pod storage, persistent storage using a PersistentVolumeClaim (PVC), and the use of Kubernetes Secrets for sensitive configuration. It uses a dedicated `storage-security-lab` Namespace and is designed for a local learning cluster such as Minikube.

> **Security note:** Kubernetes Secret values are base64-encoded in API representations; base64 is not encryption. The sample credentials in this lab are disposable placeholders only. Do not use real credentials, commit secrets to source control, or treat a Secret alone as a complete security boundary.

## Learning goals

- Compare container filesystems, `emptyDir`, and persistent volumes
- Create and mount a PVC
- Understand how data behaves when a Pod is restarted or replaced
- Create a Secret and expose its values as environment variables and files
- Review safe handling and cleanup of sensitive data

## Prerequisites

Check cluster access and available storage classes:

```powershell
kubectl cluster-info
kubectl get nodes
kubectl get storageclass
```

Minikube normally provides a default StorageClass. If no StorageClass is available, the dynamic PVC example may remain `Pending`; use a cluster with a configured storage provisioner before continuing.

## 1. Create an isolated Namespace

```powershell
kubectl create namespace storage-security-lab
```

This keeps the lab objects separate from workloads in other Namespaces. The commands below specify the Namespace explicitly.

## 2. Observe container-local storage

Create `ephemeral-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ephemeral-demo
  namespace: storage-security-lab
spec:
  containers:
    - name: writer
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: scratch
          mountPath: /shared
  volumes:
    - name: scratch
      emptyDir: {}
```

Apply the Pod and read both files:

```powershell
kubectl apply -f ephemeral-pod.yaml
kubectl wait -n storage-security-lab --for=condition=Ready pod/ephemeral-demo --timeout=120s
kubectl exec -n storage-security-lab ephemeral-demo -- sh -c 'echo "Stored in the container filesystem" > /tmp/container.txt'
kubectl exec -n storage-security-lab ephemeral-demo -- sh -c 'echo "Stored in the Pod emptyDir" > /shared/pod.txt'
kubectl exec -n storage-security-lab ephemeral-demo -- cat /tmp/container.txt
kubectl exec -n storage-security-lab ephemeral-demo -- cat /shared/pod.txt
```

The container filesystem belongs to this container instance. `emptyDir` belongs to the Pod and can be shared by containers in that Pod. It survives a container restart while the same Pod exists, but is deleted when the Pod is removed.

Delete and recreate the Pod to compare:

```powershell
kubectl delete pod ephemeral-demo -n storage-security-lab
kubectl apply -f ephemeral-pod.yaml
kubectl wait -n storage-security-lab --for=condition=Ready pod/ephemeral-demo --timeout=120s
kubectl exec -n storage-security-lab ephemeral-demo -- sh -c 'test -f /tmp/container.txt && echo "Container file still exists" || echo "Container file was lost"'
kubectl exec -n storage-security-lab ephemeral-demo -- sh -c 'test -f /shared/pod.txt && echo "emptyDir file still exists" || echo "emptyDir file was lost"'
```

Both checks should report that the files were lost. The container's writable layer belongs to the old container instance, and the `emptyDir` belonged to the deleted Pod.

## 3. Provision a PersistentVolumeClaim

A PVC requests storage from the cluster. A StorageClass may dynamically provision the backing PersistentVolume (PV). Create `persistent-claim.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: lab-data
  namespace: storage-security-lab
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

Apply the claim and inspect its state:

```powershell
kubectl apply -f persistent-claim.yaml
kubectl get pvc lab-data -n storage-security-lab
kubectl describe pvc lab-data -n storage-security-lab
```

Some StorageClasses delay binding until a Pod uses the claim, so `Pending` may be normal at this point. `ReadWriteOnce` generally allows read-write mounting on one node at a time; it does not necessarily mean only one Pod on that node can mount it. Supported access modes depend on the storage provider.

## 4. Mount the PVC and write data

Create `persistent-storage-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: persistent-demo
  namespace: storage-security-lab
spec:
  containers:
    - name: writer
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          echo "This file is stored on the PVC" > /data/persistent.txt
          sleep 3600
      volumeMounts:
        - name: persistent-data
          mountPath: /data
  volumes:
    - name: persistent-data
      persistentVolumeClaim:
        claimName: lab-data
```

Apply the Pod and check that the PVC becomes `Bound`:

```powershell
kubectl apply -f persistent-storage-pod.yaml
kubectl wait -n storage-security-lab --for=condition=Ready pod/persistent-demo --timeout=120s
kubectl get pvc,pv -n storage-security-lab
kubectl exec -n storage-security-lab persistent-demo -- cat /data/persistent.txt
```

The Pod mounts the claim at `/data`; the file is stored on the volume rather than only in the container's writable layer.

## 5. Replace the Pod and verify persistence

Delete the Pod without deleting its PVC:

```powershell
kubectl delete pod persistent-demo -n storage-security-lab
kubectl apply -f persistent-storage-pod.yaml
kubectl wait -n storage-security-lab --for=condition=Ready pod/persistent-demo --timeout=120s
kubectl exec -n storage-security-lab persistent-demo -- cat /data/persistent.txt
```

The existing file should still be present because the replacement Pod mounts the same claim. A PVC can outlive a Pod; deleting the PVC is a separate operation and may cause the backing volume or its data to be deleted depending on the reclaim policy.

## 6. Create a Secret for sample credentials

For this disposable exercise, create a Secret manifest with placeholder values. Create `lab-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-credentials
  namespace: storage-security-lab
type: Opaque
stringData:
  username: lab-user
  password: replace-with-a-temporary-value
```

`stringData` lets you provide strings in the manifest; Kubernetes converts them into the encoded `data` representation when storing the Secret. Treat this file as sensitive if you replace the placeholders with real values. Do not commit it or share it.

Apply and inspect only the Secret metadata:

```powershell
kubectl apply -f lab-secret.yaml
kubectl get secret app-credentials -n storage-security-lab
kubectl describe secret app-credentials -n storage-security-lab
```

Avoid printing Secret contents in shared terminals, logs, screenshots, or chat. `kubectl describe secret` lists key names and sizes without displaying their values.

## 7. Inject Secret values into a Pod

Create `secret-consumer.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-consumer
  namespace: storage-security-lab
spec:
  containers:
    - name: app
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          echo "Secret environment variables are set."
          sleep 3600
      env:
        - name: APP_USERNAME
          valueFrom:
            secretKeyRef:
              name: app-credentials
              key: username
        - name: APP_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-credentials
              key: password
      volumeMounts:
        - name: credentials
          mountPath: /var/run/credentials
          readOnly: true
  volumes:
    - name: credentials
      secret:
        secretName: app-credentials
        defaultMode: 0400
```

Apply the Pod and verify that the keys are available without printing their contents:

```powershell
kubectl apply -f secret-consumer.yaml
kubectl wait -n storage-security-lab --for=condition=Ready pod/secret-consumer --timeout=120s
kubectl exec -n storage-security-lab secret-consumer -- sh -c 'test -n "$APP_USERNAME" && test -n "$APP_PASSWORD" && echo "Secret environment variables are set"'
kubectl exec -n storage-security-lab secret-consumer -- ls -l /var/run/credentials
```

The Secret keys are available as environment variables and read-only files under `/var/run/credentials`. Environment variables are set when a container starts; if Secret values change, restart or recreate Pods that consume them as environment variables. Secret volume projections update eventually, but an application may need to reload the files.

## 8. Understand Secret security boundaries

- Base64 encoding is reversible and does not provide confidentiality.
- Limit access to Secrets with Kubernetes RBAC; users who can read a Secret can obtain its values.
- Enable encryption at rest for the cluster's Secret data in etcd where supported.
- Avoid placing literal production credentials in manifests, source control, command history, or logs.
- Use an external secret-management system when required by your security policy.

## 9. Clean up

Review the objects before deletion:

```powershell
kubectl get all,pvc,secret -n storage-security-lab
```

Delete the Namespace to remove the lab Pods and Secret:

```powershell
kubectl delete namespace storage-security-lab
```

> **Data-loss warning:** Deleting a PVC may delete its backing volume or data, depending on the StorageClass reclaim policy. Confirm that the data is disposable before removing the claim. In this lab the data is disposable, and deleting the Namespace deletes its PVC.

Remove the manifests created in the repository directory:

```powershell
Remove-Item ephemeral-pod.yaml, persistent-claim.yaml, persistent-storage-pod.yaml, lab-secret.yaml, secret-consumer.yaml -ErrorAction SilentlyContinue
```

## Key takeaways

- Container writable layers and `emptyDir` are not durable storage for a replaced Pod.
- A PVC requests storage independently of an individual Pod and can be mounted by replacement Pods.
- Secrets are intended for sensitive configuration, but require careful access control and secure cluster configuration.
- Environment variables and mounted files are different ways to provide Secret values to a container.
- Always consider data retention and reclaim policy before deleting claims.

## References

- [Volumes](https://www.geeksforgeeks.org/devops/kubernetes-volumes/)
- [Secrets](https://www.geeksforgeeks.org/devops/kubernetes-secrets/)
- [Working with Secrets](https://www.geeksforgeeks.org/devops/kubernetes-working-with-secrets/)
- [How to set up a Kubernetes cluster on a local machine using minikube](https://www.geeksforgeeks.org/node-js/how-to-set-up-kubernetes-cluster-on-local-machine-using-minikube/)
- [Physical Servers vs Virtual Machines vs Containers](https://www.geeksforgeeks.org/devops/kubernetes-physical-servers-vs-virtual-machines-vs-containers/)
