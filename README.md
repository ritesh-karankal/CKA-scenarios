# CKA Scenarios: my lab solutions

I'm relearning Kubernetes from the basics by solving hands-on labs. For each one, I write down the solution, and what I learned.

## What I'm following

- **Book:** *CKA Scenarios* by Saiyam Pathak (Kubernetes v1.37). [Get it on Gumroad](https://saiyampathak.gumroad.com/l/cka).
- **Labs:** I solve the exercises in the free browser labs on [Killercoda](https://killercoda.com/saiyampathak/course/book-labs).

## Labs

I number the labs in the order I solve them, so they don't match the book's scenario numbers.

| Lab | Topics | Book scenarios | Status |
|---|---|---|---|
| [Lab 1: Pod lifecycle](lab-07-pod-lifecycle/README.md) | Pods, init containers, sidecars, shared volumes | 2, 3, 4, 18 | Done |
| [Lab 2: Static Pods and container logs](lab-08-static-pods-and-logs/README.md) | Static Pods, mirror Pods, logs from crashed containers | 7, 19 | Done |
| [Lab 3: Deployments and rollbacks](lab-06-rollout-recovery/README.md) | Create, update and roll back a Deployment | 12, 13, 14 | Done |
| Lab 11: Services and NetworkPolicy | Service types, reaching Pods by name, allowing or blocking traffic between Pods | 15, 21 | Next |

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
