# Lab 1: Pod lifecycle

[Open the lab on Killercoda](https://killercoda.com/saiyampathak/course/book-labs/07-pod-lifecycle) · Namespace: `book-cka-pods` · [Back to all labs](../README.md)

The YAML files are in [`manifests/`](manifests/).

## Scenario 2: create a Pod and extract its image

**Task:** create an nginx Pod named `saiyam` and save only its image name to a file.

```bash
kubectl run saiyam --image=nginx:1.28.0 -n book-cka-pods

kubectl get pod saiyam -n book-cka-pods \
  -o jsonpath='{.spec.containers[0].image}' > ~/book-labs/cka-07-pod-lifecycle/image.txt

cat ~/book-labs/cka-07-pod-lifecycle/image.txt
# nginx:1.28.0
```

**What I learned**
- Forgot `kubectl run` creates a Pod. `kubectl create pod` does not exist. This silly mistake humbled me at start. LOL
- `grep` searches text, but `jsonpath` follows a path. `containers` is a list, so it needs `[0]`.
- Without `-n`, my Pod went to the `default` namespace.
-  `>` replaces a file's content and `>>` appends to the file.

---

## Scenario 3: init container

**Task:** an init container writes `hello world`, and nginx serves it.

```yaml
# init-web.yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-web
  namespace: book-cka-pods
spec:
  containers:
  - name: web
    image: nginx:1.28.0
    ports:
    - containerPort: 80
    volumeMounts:
    - name: workdir
      mountPath: /usr/share/nginx/html
  initContainers:
  - name: sam-init
    image: busybox:1.37.0
    command: 
    - sh
    - "-c"
    - "echo 'hello world' > /work-dir/index.html"
    volumeMounts:
    - name: workdir 
      mountPath: "/work-dir"
  dnsPolicy: Default
  volumes:
  - name: workdir
    emptyDir: {}
```

```bash
kubectl apply -f manifests/init-web.yaml -n book-cka-pods
kubectl exec pod/init-web -n book-cka-pods -c web -- curl -s localhost
# hello world
```

**What I learned**
- `Running` does not mean working. I have to test the result. My Pod was `Running`, but the page returned `403 Forbidden`.
- `>` is a shell feature. Without `sh -c`, `echo` printed it as text and the file was never written.
- curl localhost in nginx gave `403 Forbidden`. nginx was up, so the page itself was missing. The init container was supposed to write it, so I checked its logs with `kubectl logs init-web -c sam-init`. It had printed `hello world > /work-dir/index.html` as plain text.`kubectl logs <pod> -c <init-container>` showed me the cause.
- An init container has to finish before the main container starts.
- Two containers can mount the same volume at different paths.

---

## Scenario 4a: two containers in one Pod

**Task:** run nginx and Redis in one Pod, and prove that Redis responds.

```yaml
# multi.yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi
  namespace: book-cka-pods
spec:
  containers:
  - name: web
    image: nginx:1.28.0
    ports:
    - containerPort: 80
  - name: database
    image: redis:7.4.5
```

```bash
kubectl apply -f manifests/multi.yaml
kubectl exec multi -n book-cka-pods -c database -- redis-cli ping
# PONG
```

**What I learned**
- Containers in one Pod share `localhost`. The port decides who answers: nginx on 80, Redis on 6379.
- Redis doesn't speak HTTP, so I test it with `redis-cli ping`, not `curl`.
- Copying old YAML brings lines I don't need. I should be able to explain every line.

---

## Scenario 4b: native sidecar

**Task:** one container writes a log file, and a sidecar prints it.

```yaml
# log-demo.yaml
apiVersion: v1
kind: Pod
metadata:
  name: log-demo
  namespace: book-cka-pods
spec:
  containers:
  - name: writer
    image: busybox:1.37.0
    command:
    - sh
    - "-c"
    - "while true; do echo 'learning Kubernetes' >> /logs/app.log; sleep 2; done"
    volumeMounts:
    - name: workdir
      mountPath: /logs
  initContainers:
  - name: log-reader
    image: busybox:1.37.0
    restartPolicy: Always
    command: 
    - sh
    - "-c"
    - "touch /logs/app.log; tail -f /logs/app.log"
    volumeMounts:
    - name: workdir 
      mountPath: "/logs"
  dnsPolicy: Default
  volumes:
  - name: workdir
    emptyDir: {} 
```

```bash
kubectl apply -f manifests/log-demo.yaml
kubectl logs log-demo -n book-cka-pods -c log-reader
# learning Kubernetes
# learning Kubernetes
# ...
```

**What I learned**
- A native sidecar goes under `initContainers` with `restartPolicy: Always`.
- It starts before the main container, so the log file may not exist yet. `touch` creates it first as the log file before `tail` reads it.
- A volume mounts as a folder, not as a file.
- The shape of a shell loop is `while true; do ...; sleep 2; done`.

---

## Scenario 18: share a volume between three containers

**Task:** `c1` and `c2` each write one line. `c3` reads both in order, even if it starts first.

```yaml
# shared.yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared
  namespace: book-cka-pods
spec:
  restartPolicy: Never
  containers:
  - name: c3
    image: busybox:1.37.0
    command:
    - sh
    - "-c"
    - "until test -f /work/c1.txt && test -f /work/c2.txt; do sleep 1; done; cat /work/c1.txt; cat /work/c2.txt"
    volumeMounts:
    - name: workdir
      mountPath: /work
  - name: c1
    image: busybox:1.37.0
    command:
    - sh
    - "-c"
    - "echo 'Hello from c1 container' > /work/c1.txt"
    volumeMounts:
    - name: workdir
      mountPath: /work
  - name: c2
    image: busybox:1.37.0
    command: 
    - sh
    - "-c"
    - "echo 'Hello from c2 container.' > /work/c2.txt"
    volumeMounts:
    - name: workdir 
      mountPath: "/work"
  volumes:
  - name: workdir
    emptyDir: {}    
```

```bash
kubectl apply -f manifests/shared.yaml
kubectl logs shared -n book-cka-pods -c c3
# Hello from c1 container.
# Hello from c2 container.
```

**What I learned**
- - Normal containers start at about the same time, so I can't rely on their order I can't know which normal container runs first. The reader has to wait: `until test -f <file>; do sleep 1; done`. 
- One file for each writer keeps the order under my control.
- `0/3 Completed` is fine for a Pod that is meant to finish.
- An `emptyDir` survives a container crash, but it is deleted with the Pod. To keep data, I would use a PersistentVolumeClaim.
