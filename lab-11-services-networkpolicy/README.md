# Lab 11: Services and NetworkPolicy

[Open the lab on Killercoda](https://killercoda.com/saiyampathak/course/book-labs/11-services-networkpolicy) · Namespaces: `book-cka-services`, `book-cka-policy` · [Back to all labs](../README.md)

The YAML files are in [`manifests/`](manifests/).

## Scenario 15: expose a Deployment with Services

**Task:** reach the `web` Deployment by Service name on ports 80 and 3231, through node port 31815, and with a LoadBalancer Service.

```bash
kubectl config set-context --current --namespace=book-cka-services
```

**1. Service name on port 80**

```bash
kubectl expose deploy web --name=web --port=80 --target-port=http
kubectl exec client -c client -- wget -qO- web
# <title>Welcome to nginx!</title>
```

**2. Service name on port 3231**

nginx still listens on port 80. Only the Service's port is different.

```bash
kubectl expose deploy web --name=web-alt --port=3231 --target-port=80
kubectl describe svc web-alt
# Port:         <unset>  3231/TCP
# TargetPort:   80/TCP
# Endpoints:    192.168.0.166:80,192.168.0.90:80

kubectl exec client -c client -- wget -qO- web-alt:3231
```

**3. Node port 31815**

`kubectl expose` can't choose the node port, so I generated the YAML and added `nodePort` myself:

```bash
kubectl expose deploy web --name=node-web --port=80 --target-port=http \
  --type=NodePort --dry-run=client -o yaml > node-web.yaml
```

```yaml
# node-web.yaml
apiVersion: v1
kind: Service
metadata:
  name: node-web
  namespace: book-cka-services
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
    nodePort: 31815
```

```bash
kubectl apply -f manifests/node-web.yaml
kubectl get svc node-web
# node-web   NodePort   10.104.172.129   <none>   80:31815/TCP

kubectl get nodes -o wide        # INTERNAL-IP: 172.30.1.2
kubectl exec client -c client -- wget -qO- 172.30.1.2:31815
```

**4. LoadBalancer**

```bash
kubectl expose deploy web --name=public-web --port=80 --target-port=http --type=LoadBalancer
kubectl get svc public-web | tee loadbalancer-status.txt
# public-web   LoadBalancer   10.105.213.213   <pending>   80:30741/TCP

echo 'Pending: no load balancer controller in this lab.' >> loadbalancer-status.txt
```

**What I learned**
- A Service gives Pods one stable name. Pod IPs change when Pods are replaced.
- A NodePort Service has three ports: `nodePort` on the node, `port` on the Service, and `targetPort` on the container. I first put `31815` in `port`, and Kubernetes picked a random node port, `32112`.
- `kubectl describe svc` shows `Port`, `TargetPort` and `Endpoints` together. I check these first when a Service doesn't work.
- The types build on each other. My LoadBalancer Service also got a cluster IP and a node port.
- `EXTERNAL-IP` stays `<pending>` when nothing in the cluster can create a load balancer.

---

## Scenario 21: allow one group of Pods to reach a backend

**Task:** block all incoming traffic to the backend's namespace. Then allow only Pods labelled `role=allowed`, from the frontend namespace, on TCP port 80.

```bash
kubectl config set-context --current --namespace=book-cka-policy
```

**1. Test before adding any policy**

```bash
kubectl get pod -o wide          # backend: 192.168.0.222
kubectl exec trusted -n book-cka-frontend -- wget -T 3 -qO- 192.168.0.222:8080
# book-network
```

**2. Find the labels**

```bash
kubectl get pods -n book-cka-frontend --show-labels
kubectl get ns --show-labels
```

**3. Block all incoming traffic**

```yaml
# networkpolicy-default-deny.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: book-cka-policy
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

```bash
kubectl apply -f manifests/networkpolicy-default-deny.yaml
```

**4. Allow only the frontend Pods, on port 80**

```yaml
# networkpolicy-frontend-only.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-only
  namespace: book-cka-policy
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: allowed
      namespaceSelector:
        matchLabels:
          book-labs.example/team: frontend
    ports:
    - protocol: TCP
      port: 80
```

```bash
kubectl apply -f manifests/networkpolicy-frontend-only.yaml
```

**5. Change one thing at a time and test**

```bash
# Right label, right namespace, right port
kubectl exec trusted -n book-cka-frontend -- wget -T 3 -qO- 192.168.0.222

# Wrong label
kubectl exec wrong-label -n book-cka-frontend -- wget -T 3 -qO- 192.168.0.222

# Wrong namespace
kubectl exec trusted -n book-cka-other -- wget -T 3 -qO- 192.168.0.222

# Wrong port
kubectl exec trusted -n book-cka-frontend -- wget -T 3 -qO- 192.168.0.222:8080
```

| Client | Namespace | Port | Result |
|---|---|---|---|
| `trusted` | `book-cka-frontend` | 80 | `book-network` |
| `wrong-label` | `book-cka-frontend` | 80 | Blocked |
| `trusted` | `book-cka-other` | 80 | Blocked |
| `trusted` | `book-cka-frontend` | 8080 | Blocked |

**What I learned**
- `podSelector: {}` means every Pod in the namespace. With `Ingress` and no `ingress` rules, nothing can get in.
- One dash under `from` means the Pod label **and** the namespace label must match. Two dashes make two separate rules, and then `wrong-label` would get in, because it is in the frontend namespace.
- Policies add up. When I deleted only `frontend-only`, everything was blocked, because `default-deny` was still there.
- Blocked traffic hangs. It isn't refused straight away. `connection refused` would mean that I had reached the Pod.
- I test before and after adding a policy. A timeout alone doesn't prove that the policy caused it.

---

## References

- [Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
