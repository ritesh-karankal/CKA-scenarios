# Lab 08: Static Pods and container logs

[Open the lab on Killercoda](https://killercoda.com/saiyampathak/course/book-labs/08-static-pods-logs) · Namespace: `book-cka-hostpods` · [Back to all labs](../README.md)

The YAML files are in [`manifests/`](manifests/).

## Scenario 7: static Pod

**Task:** create a static Pod, save its mirror Pod's name, then delete the mirror Pod and see what happens.

I saved this file in `/etc/kubernetes/manifests` on the node, without using `kubectl apply`:

```yaml
# book-cka-static.yaml
apiVersion: v1
kind: Pod
metadata:
  name: book-cka-static
  namespace: book-cka-hostpods
spec:
  containers:
  - name: web
    image: nginx:1.28.0
    ports:
    - containerPort: 80
```

```bash
cd ~/book-labs/cka-08-static-pods-logs

# Save the mirror Pod's name
kubectl get pod book-cka-static-controlplane -n book-cka-hostpods \
  -o jsonpath='{.metadata.name}' > mirror-name.txt

# Save its uid, then delete it
kubectl get pod book-cka-static-controlplane -n book-cka-hostpods \
  -o jsonpath='{.metadata.uid}' > mirror-before.txt
kubectl delete pod book-cka-static-controlplane -n book-cka-hostpods

# Look at it again
kubectl get pod book-cka-static-controlplane -n book-cka-hostpods -o yaml
```

| Field | Before delete | After delete |
|---|---|---|
| `uid` | `2e8d0ffc-...` | `57eeae14-...` |
| `containerID` | `79f4a209fdb7...` | `79f4a209fdb7...` |
| `restartCount` | 0 | 0 |

**What I learned**
- I didn't know what a static Pod and mirror pod name was before this lab. The kubelet runs a static Pod from a file on the node. I did not need to restart the kubelet. The scheduler is not involved. In a kubeadm cluster, the control plane itself runs this way, including the API server.
- The mirror Pod's name is the Pod's name plus the node's name.
- After I deleted the mirror Pod, it came back with a new `uid`, but the container was still the same one.
- I could have set the current namespce using `kubectl config set-context --current --namespace=book-cka-hostpods`
---

## Scenario 19: save logs from the right container

**Task:** save the logs of container `c2` in the Pod `logs-demo`, and the logs of `app` in the Pod `crash` from before it restarted.

```bash
cd ~/book-labs/cka-08-static-pods-logs

# See the Pods: READY 2/2 = two containers, RESTARTS 1 = it crashed once
kubectl get pods -n book-cka-hostpods

# CHECK: see the which pod has what containers
kubectl get pod crash -n book-cka-hostpods -o jsonpath='{.spec.containers}' | jq 
kubectl get pod crash -n book-cka-hostpods -o jsonpath='{.spec.containers}' | jq 

# Choose one container in a Pod that has two
kubectl logs logs-demo -c c2 -n book-cka-hostpods > c2.txt

# The current log doesn't explain the crash
kubectl logs crash -c app -n book-cka-hostpods > previous.txt
cat previous.txt
# restarted

# Find the option for older logs
kubectl logs --help | grep -i previous

# Logs from before the restart
kubectl logs crash -c app -n book-cka-hostpods --previous > previous.txt
cat previous.txt
# ERROR: missing configuration
```

**What I learned**
- Plain `kubectl logs` shows only the container running now. For me it printed `restarted`, which did not explain the crash.
- `RESTARTS 1` tells me there are older logs to look at.
- `--previous` shows the logs of the container that crashed.
- I could have set the current namespce using `kubectl config set-context --current --namespace=book-cka-hostpods`

