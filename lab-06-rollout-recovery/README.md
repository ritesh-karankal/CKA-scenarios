# Lab 06: Deployments and rollbacks

[Open the lab on Killercoda](https://killercoda.com/saiyampathak/course/book-labs/06-rollout-recovery) · Namespace: `book-cka-rollout` · [Back to all labs](../README.md)

I set the namespace once, so I don't need `-n` in every command:

```bash
kubectl config set-context --current --namespace=book-cka-rollout
```

## Scenario 12: create a Deployment

**Task:** create an nginx Deployment with three replicas, then save its YAML and each Pod's name and node.

**1. Create it, wait for `3/3`, and save the YAML**

```bash
kubectl create deployment created --image=nginx:1.28.0 --replicas=3
kubectl get deploy
# created       3/3     3            3           57s

kubectl get deploy created -o yaml > ~/book-labs/cka-06-rollout-recovery/created.yaml
```

**2. Find out how to print only two fields**

`-o wide` shows the node, but also many columns I don't need. I looked for another output format in the help, and for the path to the node's name in a Pod's YAML:

```bash
kubectl get pods --help
# the examples show -o custom-columns=TITLE:path,TITLE:path also to look how to not print the headers with --no-headers=true

kubectl get pods -o yaml
# the node is in .spec.nodeName
```

**3. Print the Pod names and nodes, then save them**

```bash
kubectl get pod --selector=app=created \
  -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName \
  --no-headers=true > ~/book-labs/cka-06-rollout-recovery/pods-nodes.txt

cat ~/book-labs/cka-06-rollout-recovery/pods-nodes.txt
# created-864cd66bdc-2xgs5   controlplane
# created-864cd66bdc-h2nxw   controlplane
# created-864cd66bdc-p9ntc   controlplane
```

**What I learned**
- The Deployment creates a ReplicaSet, and the ReplicaSet creates the Pods `kubectl get rs` shows one for my Deployment. The Pod names show how they are connected:

| Part of `created-864cd66bdc-2xgs5` | Where it comes from |
|---|---|
| `created` | The Deployment's name |
| `864cd66bdc` | A hash of the Pod template. `created-864cd66bdc` is the ReplicaSet's name |
| `2xgs5` | A random ending, different for each Pod |
- `custom-columns` is the right tool for a few fields from many Pods. 
- A label selector needs a key and a value. `--selector=created` returned no Pods and no error, because it looks for a label **key** called `created`. `--selector=app=created` works.
- Replicas don't have to run on different nodes.

---

## Scenario 13: update a Deployment's image

**Task:** update `update-demo` to `nginx:1.28.0`, using `RollingUpdate` with `maxUnavailable: 0` and `maxSurge: 1`. Wait for complete replacement.

**1. Check the current image and the container's name**

```bash
kubectl get deploy -o wide
# update-demo   4/4   4   4   54m   nginx   nginx:1.27.5   app=update-demo
```

**2. Set the rollout rule before changing the image**

```bash
kubectl edit deployment update-demo
```

```yaml
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

```bash
kubectl get deployment update-demo -o jsonpath='{.spec.strategy.rollingUpdate}'
# {"maxSurge":1,"maxUnavailable":0}
```

**3. Change the image and wait**

I used `kubectl rollout --help` to find the command that waits for a rollout: `status`.

```bash
kubectl set image deployment/update-demo nginx=nginx:1.28.0
kubectl rollout status deployment/update-demo
# deployment "update-demo" successfully rolled out

kubectl get deploy -o wide
# update-demo   4/4   4   4   16m   nginx   nginx:1.28.0   app=update-demo
```

**What I learned**
- Changing the image starts the rollout immediately, so the rule has to be set first.
- `maxSurge: 1` allows one extra Pod. `maxUnavailable: 0` means no old Pod is removed until a new one is ready. The cost is that the cluster needs room for one more Pod.
- In `kubectl set image`, the name on the left of `=` is the **container's** name, not the Deployment's.
- `image updated` only means Kubernetes accepted the change. `rollout status` tells me when it has finished.
- `READY 4/4` alone can be misleading, because old Pods count as ready too. `UP-TO-DATE` shows how many Pods are on the new version.

---

## Scenario 14: roll back a Deployment

**Task:** the second release of `web` has an image that doesn't exist. Complete a good upgrade to `nginx:1.28.0`, then roll back to revision 1 (`nginx:1.27.5`) and save the history.

**1. Find the problem**

```bash
kubectl get pod --selector=app=web
# web-5ccf549d8c-84j6h   1/1     Running
# web-5ccf549d8c-8szr8   1/1     Running
# web-5ccf549d8c-fqnxp   1/1     Running
# web-6ff78c47b6-ks7w4   0/1     ImagePullBackOff
# web-6ff78c47b6-phdtj   0/1     ImagePullBackOff
```

**2. Look at the history, and at each revision's image**

```bash
kubectl rollout history deployment/web
# 1         Working release
# 2         Broken release

kubectl rollout history deployment/web --revision=1
# Image: nginx:1.27.5

kubectl rollout history deployment/web --revision=2
# Image: nginx:book-missing-release
```

**3. Upgrade, then fix the change cause**

```bash
kubectl set image deployment/web nginx=nginx:1.28.0

kubectl rollout history deployment/web
# 3         Broken release      <- the new revision copied the old note
```

In the examples of `kubectl annotate --help`, I found `--overwrite`, which replaces an annotation that already exists:

```bash
kubectl annotate --overwrite deploy web kubernetes.io/change-cause='Successful upgrade'
kubectl rollout history deployment/web --revision=3
# change-cause: Successful upgrade
# Image: nginx:1.28.0
```

**4. Roll back to the working release**

Plain `undo` goes back one step, which here is the broken release. I looked for a way to choose the revision:

```bash
kubectl rollout undo --help | grep -i revision
# --to-revision=0: The revision to rollback to. Default to 0 (last revision).

kubectl rollout undo deployment/web --to-revision=1
kubectl get deploy -o wide
# web   4/4   4   4   39m   nginx   nginx:1.27.5   app=web

kubectl rollout history deployment/web > ~/book-labs/cka-06-rollout-recovery/history.txt
cat ~/book-labs/cka-06-rollout-recovery/history.txt
# 2         Broken release
# 3         Successful upgrade
# 4         Working release
```

**5. Save the upgraded Deployment as JSON**

I missed the "First record" statement in lab and the book's solution also saves the upgraded Deployment, so I went back to that revision, saved it, and rolled back again. The revision numbers move each time:

```bash
kubectl rollout undo deployment/web --to-revision=3
kubectl rollout status deployment/web
kubectl get deploy web -o json > ~/book-labs/cka-06-rollout-recovery/successful-upgrade.json

kubectl rollout undo deployment/web --to-revision=4
kubectl rollout history deployment/web > ~/book-labs/cka-06-rollout-recovery/history.txt
# 2         Broken release
# 5         Successful upgrade
# 6         Working release
```

**What I learned**
- A bad release doesn't have to take the app down. The new Pods never became ready, so Kubernetes kept 3 old Pods running.
- Each change to the Pod template creates a new ReplicaSet. When the rollout finishes, the old one stays with 0 Pods, so there is something to roll back to. After my rollback, the Pods had the same hash as the first working release: `5ccf549d8c`.
- A rollback moves the revision number forward. Revision 1 became revision 4 when I first rolled back to it, and revision 6 when I rolled back to it again. I check the history before every `undo`, and choose by the note **and** the image.
- The change cause is only an annotation written by a person. It can be wrong or out of date, so I also check the image with `--revision`.
- Plain `kubectl rollout undo` goes back only one step. After my upgrade, that was the broken release, so I used `--to-revision=1`.
- A new revision copies the old change cause. My good upgrade was labelled "Broken release" until I changed the note with `kubectl annotate --overwrite`.
---

## References

- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
- [kubectl rollout](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/)
- [kubectl annotate](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_annotate/)
