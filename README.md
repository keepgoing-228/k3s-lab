# k3s-lab

A personal k3s learning lab: hands-on exercises working from Kubernetes workload
primitives toward the building blocks of a multi-tenant GPU compute platform
(resource quotas, scheduling, persistent storage).

## Layout

```
manifests/
├── 01-basics/          Pod → Deployment → Service (labels, reconciliation, ClusterIP)
├── 02-scheduling/      Resource requests/limits and FailedScheduling (Pending pods)
├── 03-multi-tenancy/   Namespace + ResourceQuota + LimitRange (admission rejection)
└── 04-storage/         PVC + StorageClass with k3s local-path ("pod dies, data survives")
learning-note/          Dated study notes with the full walkthroughs (Traditional Chinese)
```

## Usage

Each exercise directory can be applied as a whole, from the repo root:

```bash
kubectl apply -f manifests/01-basics/
```

The step-by-step experiments, failure-mode analysis, and kubectl cheat sheet live
in [`learning-note/`](learning-note/) — start with `0728.md`.

Note: `manifests/04-storage/` uses the `local-path` StorageClass, which is
k3s-specific.
