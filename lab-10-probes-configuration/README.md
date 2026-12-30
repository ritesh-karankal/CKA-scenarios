# Lab 10: Probes and configuration

[Open the lab on Killercoda](https://killercoda.com/saiyampathak/course/book-labs/10-probes-configuration) · Namespaces: `book-cka-config`, `book-cka-probes` · [Back to all labs](../README.md)

The YAML files are in [`manifests/`](manifests/).

## Scenario 26: use a ConfigMap and a Secret in a Pod

**Task:** give `demo-pod` the ConfigMap values as environment variables and as files, and set `DATABASE_PASSWORD` from a Secret. The Pod must tolerate the taint `book-labs.example/pool=apps:NoSchedule`.

```bash
kubectl config set-context --current --namespace=book-cka-config
```

**1. Create the ConfigMap**

```console
$ kubectl create configmap demo --from-literal=colour="green" --from-literal=name="saiyam" --from-literal=exam="cka"
configmap/demo created

$ kubectl get cm
NAME               DATA   AGE
demo               3      5s
kube-root-ca.crt   1      5m43s

$ kubectl get cm demo -o yaml
apiVersion: v1
data:
  colour: green
  exam: cka
  name: saiyam
kind: ConfigMap
metadata:
  name: demo
  namespace: book-cka-config
```

**2. Create the Secret**

The lab gives a fake password for practice. I still keep it out of this repo.

```console
$ kubectl create secret generic cka-demo --from-literal=password="<fake value from the lab>"
secret/cka-demo created

$ kubectl get secret cka-demo -o yaml
apiVersion: v1
data:
  password: <base64 value>
kind: Secret
metadata:
  name: cka-demo
  namespace: book-cka-config
type: Opaque
```

**3. Create the Pod**

```yaml
# demo-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo-pod
  namespace: book-cka-config
spec:
  volumes:
  - name: config-volume
    configMap:
      name: demo
  containers:
  - name: demo
    image: busybox:1.37.0
    command:
    - sleep
    - "3600"
    envFrom:
    - configMapRef:
        name: demo
    env:
    - name: DATABASE_PASSWORD
      valueFrom:
        secretKeyRef:
          name: cka-demo
          key: password
    volumeMounts:
    - name: config-volume
      readOnly: true
      mountPath: "/etc/config"
  tolerations:
  - key: book-labs.example/pool
    operator: Equal
    value: apps
    effect: NoSchedule
```

```console
$ kubectl apply -f manifests/demo-pod.yaml
pod/demo-pod created

$ kubectl get pods
NAME       READY   STATUS    RESTARTS   AGE
demo-pod   1/1     Running   0          3s
```

**4. Check the environment variables**

```console
$ kubectl exec demo-pod -- env
colour=green
exam=cka
name=saiyam
DATABASE_PASSWORD=<fake value from the lab>
...
```

**5. Check the files**

```console
$ kubectl exec demo-pod -- ls /etc/config
colour
exam
name

$ kubectl exec demo-pod -- cat /etc/config/exam
cka
```

**6. Change the ConfigMap while the Pod is running**

I changed `colour` from `green` to `blue` and did not restart the Pod:

```console
$ kubectl exec demo-pod -- cat /etc/config/colour
green

$ kubectl edit cm demo
configmap/demo edited

$ kubectl exec demo-pod -- cat /etc/config/colour
blue

$ kubectl exec demo-pod -- env
colour=green
...
```

| Where | Before | After |
|---|---|---|
| File `/etc/config/colour` | `green` | `blue` |
| Variable `colour` | `green` | `green` |

**What I learned**
- `env` sets one variable, and `secretKeyRef` or `configMapKeyRef` points to **one key**. `envFrom` with `configMapRef` brings in **all** keys at once.
- When a ConfigMap is mounted as a volume, each key becomes a file, and the file's content is the value.
- After I changed the ConfigMap, the mounted file was updated, but the environment variable kept its old value.
- A Secret's value is only base64, not encrypted, so anyone can decode it. I don't commit Secrets to Git.
- A taint on a node keeps Pods away. A toleration lets a Pod run there, but it doesn't send the Pod to that node.
- `tolerations` and `volumes` belong to the whole Pod, so they go under `spec`. `env` and `volumeMounts` belong to one container.
- Each word in `command` is a separate list item, and numbers need quotes: `"3600"`.

---

## Scenario 32: probes, resource limits and scheduling

**Task:** run two healthy `web` Pods on the tainted node, with resource settings and three probes. Limit each container in the namespace to 256Mi of memory. Then show that a Pod can be `Running` without being ready for traffic.

```bash
kubectl config set-context --current --namespace=book-cka-probes
```

**1. Find the node's label**

```console
$ kubectl get nodes --show-labels
...,book-labs.example/pool=apps,...
```

**2. Create the Deployment**

```yaml
# web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: web
  name: web
  namespace: book-cka-probes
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
      - image: nginx:1.28.0
        name: nginx
        ports:
        - name: http
          containerPort: 80
        readinessProbe:
          httpGet:
            path: /
            port: http
        startupProbe:
          httpGet:
            path: /
            port: http
        livenessProbe:
          httpGet:
            path: /
            port: http
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "300m"
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: book-labs.example/pool
                operator: In
                values:
                - apps
      tolerations:
      - key: book-labs.example/pool
        operator: Equal
        value: apps
        effect: NoSchedule
```

```console
$ kubectl apply -f manifests/web.yaml
deployment.apps/web created

$ kubectl rollout status deploy/web
deployment "web" successfully rolled out

$ kubectl get pods -o wide
NAME                  READY   STATUS    RESTARTS   AGE   IP              NODE
web-fc8bbb765-lgl6b   1/1     Running   0          24s   192.168.0.73    controlplane
web-fc8bbb765-tn7ld   1/1     Running   0          24s   192.168.0.135   controlplane
```

**3. Create the Service**

```console
$ kubectl expose deploy web --name=web --port=80 --target-port=80
service/web exposed
```

**4. Set a memory maximum for every container in the namespace**

```yaml
# limit-range.yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: container-limits
  namespace: book-cka-probes
spec:
  limits:
  - max:
      memory: 256Mi
    type: Container
```

```console
$ kubectl apply -f manifests/limit-range.yaml
limitrange/container-limits created

$ kubectl describe limitrange container-limits
Type        Resource  Min  Max    Default Request  Default Limit  Max Limit/Request Ratio
----        --------  ---  ---    ---------------  -------------  -----------------------
Container   memory    -    256Mi  256Mi            256Mi          -
```

A Pod that asks for more is rejected before it is created:

```console
$ kubectl run too-large --image=nginx:1.28.0 --dry-run=server --overrides='{"spec":{"containers":[{"name":"web","image":"nginx:1.28.0","resources":{"limits":{"memory":"512Mi"}}}]}}'
Error from server (Forbidden): pods "too-large" is forbidden: maximum memory usage per Container is 256Mi, but limit is 512Mi
```

**5. Create a Pod that is Running but not ready**

Its readiness probe asks for a page that doesn't exist:

```yaml
# unready.yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: unready
  name: unready
  namespace: book-cka-probes
spec:
  containers:
  - image: nginx:1.28.0
    name: unready
    ports:
    - name: http
      containerPort: 80
    readinessProbe:
      httpGet:
        path: /missing
        port: http
  tolerations:
  - key: book-labs.example/pool
    operator: Equal
    value: apps
    effect: NoSchedule
```

```console
$ kubectl apply -f manifests/unready.yaml
pod/unready created

$ kubectl expose pod unready --name=unready --port=80 --target-port=80
service/unready exposed

$ kubectl get pod unready
NAME      READY   STATUS    RESTARTS   AGE
unready   0/1     Running   0          2m19s

$ kubectl describe pod unready | grep -i readiness
Warning  Unhealthy  2m27s                kubelet  Readiness probe failed: Get "http://192.168.0.57:80/missing": dial tcp 192.168.0.57:80: connect: connection refused
Warning  Unhealthy  7s (x15 over 2m26s)  kubelet  Readiness probe failed: HTTP probe failed with statuscode: 404
```

**6. Compare what the two Services see**

```console
$ kubectl get endpointslices -l kubernetes.io/service-name=unready -o yaml | grep -A4 conditions
    conditions:
      ready: false
      serving: false
      terminating: false

$ kubectl get endpointslices -l kubernetes.io/service-name=web -o yaml | grep -A4 conditions
    conditions:
      ready: true
      serving: true
      terminating: false
--
    conditions:
      ready: true
      serving: true
      terminating: false
```

| Service | Pods | `ready` | Gets traffic? |
|---|---|---|---|
| `web` | 2 | `true` | Yes |
| `unready` | 1 | `false` | No |

**What I learned**
- `Running` means the container is alive. `Ready` means it can take traffic. The unready Pod's IP is still in the EndpointSlice, but it is marked `ready: false`.
- A failed readiness probe stops traffic but doesn't restart the container. A failed liveness probe restarts it. While the startup probe hasn't passed, the other two wait.
- The first probe failed with `connection refused`, because nginx was still starting. After that it was `404`, because the page doesn't exist.
- A toleration lets a Pod onto a tainted node. Node affinity chooses the node by its label. I needed both for `web`.
- `m` is for CPU and `Mi` is for memory. I mixed them up at first.
- A LimitRange rejects a container that asks for too much, so the Pod is never created. A `Pending` Pod is different: it was accepted, but no node can take it.
- A named port (`name: http`) lets the probes use the name instead of the number.

---

## References

- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Secrets: using Secrets as files from a Pod](https://kubernetes.io/docs/concepts/configuration/secret/#using-secrets-as-files-from-a-pod)
- [Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/#concepts)
- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Assign Pods to Nodes using Node Affinity](https://kubernetes.io/docs/tasks/configure-pod-container/assign-pods-nodes-using-node-affinity/)
- [Limit Ranges](https://kubernetes.io/docs/concepts/policy/limit-range/)
