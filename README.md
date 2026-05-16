# Kapro Example: Retail Fleet

This repository models a retail checkout rollout across store and regional
clusters using Argo CD as the existing deployment backend.

```mermaid
flowchart LR
  A[pilot stores] --> B[germany stores]
  B --> C[europe region]
  C --> D[global stores]
  B --> E[manual approval]
```

The example is intentionally domain-specific so teams can see why Kapro exists:
many clusters, different risk levels, shared components, and controlled rollout
speed.

## Fleet Labels

Clusters use labels like:

- `kapro.io/tier`
- `kapro.io/region`
- `kapro.io/country`
- `retail.kapro.io/store-class`

Pipelines select clusters by these labels instead of hard-coding every store.

## Apply

```bash
kubectl apply -f clusters/
kubectl apply -f backends/
kubectl apply -f sources/
kubectl apply -f pipelines/
kubectl apply -f releases/
```

Argo `ApplicationSet` environment files remain the source of truth for store
rollouts. Kapro promotes the version fields and records fleet progress.
