# CKA Scenarios: my lab solutions

I'm relearning Kubernetes from the basics by solving hands-on labs. For each one, I write down the solution, and what I learned.

## What I'm following

- **Book:** *CKA Scenarios* by Saiyam Pathak (Kubernetes v1.37). [Get it on Gumroad](https://saiyampathak.gumroad.com/l/cka).
- **Labs:** I solve the exercises in the free browser labs on [Killercoda](https://killercoda.com/saiyampathak/course/book-labs).

## Labs

I number the labs in the order I solve them, so they don't match the book's scenario numbers.

## Labs

**Progress:** 3 of 20 labs, 9 of 38 scenarios

### Main labs

| Lab | Topics | Scenarios | Status |
|---|---|---|---|
| [01 kubeadm-bootstrap](https://killercoda.com/saiyampathak/course/book-labs/01-kubeadm-bootstrap) | Create a cluster with kubeadm | 1 | To do |
| [02 cluster-upgrade](https://killercoda.com/saiyampathak/course/book-labs/02-cluster-upgrade) | Upgrade a cluster | 10 | To do |
| [03 etcd-recovery](https://killercoda.com/saiyampathak/course/book-labs/03-etcd-recovery) | etcd backup and restore | 11 | To do |
| [04 worker-operations](https://killercoda.com/saiyampathak/course/book-labs/04-worker-operations) | NotReady worker, cordon and drain | 20, 23 | To do |
| [05 scheduling](https://killercoda.com/saiyampathak/course/book-labs/05-scheduling) | Node selectors, Pod affinity, one Pod per node | 5, 6, 9, 16 | To do |
| [06 rollout-recovery](https://killercoda.com/saiyampathak/course/book-labs/06-rollout-recovery) | Deployments, updates, rollbacks | 12, 13, 14 | [Done](lab-06-rollout-recovery/README.md) |
| [07 pod-lifecycle](https://killercoda.com/saiyampathak/course/book-labs/07-pod-lifecycle) | Pods, init containers, sidecars, shared volumes | 2, 3, 4, 18 | [Done](lab-07-pod-lifecycle/README.md) |
| [08 static-pods-logs](https://killercoda.com/saiyampathak/course/book-labs/08-static-pods-logs) | Static Pods, container logs | 7, 19 | [Done](lab-08-static-pods-logs/README.md) |
| [09 metrics-autoscaling](https://killercoda.com/saiyampathak/course/book-labs/09-metrics-autoscaling) | Memory usage, Horizontal Pod Autoscaler | 8, 31 | To do |
| [10 probes-configuration](https://killercoda.com/saiyampathak/course/book-labs/10-probes-configuration) | ConfigMaps, Secrets, probes | 26, 32 | [Done](lab-10-probes-configuration/README.md) |
| [11 services-networkpolicy](https://killercoda.com/saiyampathak/course/book-labs/11-services-networkpolicy) | Services, NetworkPolicy | 15, 21 | [Done](lab-11-services-networkpolicy/README.md)  |
| [12 csi-volumes](https://killercoda.com/saiyampathak/course/book-labs/12-csi-volumes) | Persistent storage, growing a volume | 17, 25 | To do |
| [13 helm-certificates](https://killercoda.com/saiyampathak/course/book-labs/13-helm-certificates) | Helm, CRDs and operators | 28, 30 | To do |
| [14 gateway-ingress](https://killercoda.com/saiyampathak/course/book-labs/14-gateway-ingress) | Gateway API, Ingress, TLS | 33, 34 | To do |

### More labs

| Lab | Topics | Scenarios | Status |
|---|---|---|---|
| [01 rbac](https://killercoda.com/saiyampathak/course/book-labs/01-rbac) | ServiceAccounts and permissions | 22, 24 | To do |
| [02 service-repair](https://killercoda.com/saiyampathak/course/book-labs/02-service-repair) | Fix Services, DNS and a broken app | 35, 38 | To do |
| [03 kustomize](https://killercoda.com/saiyampathak/course/book-labs/03-kustomize) | Kustomize overlays | 29 | To do |
| [04 persistent-volume](https://killercoda.com/saiyampathak/course/book-labs/04-persistent-volume) | Local volumes, reclaim policy | 36 | To do |
| [05 ha-control-plane](https://killercoda.com/saiyampathak/course/book-labs/05-ha-control-plane) | Highly available control plane | 27 | To do |
| [06 api-repair](https://killercoda.com/saiyampathak/course/book-labs/06-api-repair) | Repair the API server | 37 | To do |

## How each lab is organised

```text
lab-01-pod-lifecycle/
├── README.md      # task, commands, my mistakes, what I learned
└── manifests/     # the YAML files
```

## How I Learn

1. I read the task and try it before looking at the solution.
2. When I get stuck, I use the Kubernetes docs, `kubectl --help`, and sometimes hints from scenario brain chat when I think check should've passed.
3. I write down what went wrong and why.

## Credits

The scenarios and labs are by [Saiyam Pathak](https://killercoda.com/saiyampathak/course/book-labs). This repo has only my own solutions and notes. If you find the exercises useful, please get the book.
