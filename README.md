# kubectl-hold

Prevent GitOps controllers and Terraform from reverting your emergency changes during incidents.

When you `kubectl scale` a deployment during an outage, Flux CD and Terraform will revert it on the next reconciliation cycle. `kubectl-hold` stops that from happening.

## The problem

```
You:        kubectl scale deployment/api --replicas=10    (fix the outage)
Flux CD:    Nope, Git says replicas=3                     (reverts your fix)
Terraform:  Nope, state says replicas=3                   (reverts it again)
You:        ...the outage is back
```

## The fix

```bash
kubectl hold create deployment/api -n production
kubectl scale deployment/api --replicas=10
# ... incident proceeds, fix stays ...
kubectl hold release deployment/api -n production
```

## Install

```bash
curl -Lo /usr/local/bin/kubectl-hold \
  https://raw.githubusercontent.com/nithinmaliredd/kubectl-hold/main/kubectl-hold
chmod +x /usr/local/bin/kubectl-hold
```

kubectl discovers plugins automatically. After install, `kubectl hold` just works.

## Commands

| Command | What it does |
|---------|-------------|
| `kubectl hold create <kind/name>` | Hold a resource (Flux annotation + divergence record) |
| `kubectl hold status` | Show all active holds |
| `kubectl hold release <kind/name>` | Verify clean terraform plan, then release |
| `kubectl hold gate` | Check if terraform apply is safe (for CI pipelines) |

## How it works

1. **create** applies `kustomize.toolkit.fluxcd.io/reconcile=disabled` to suppress GitOps reconciliation and writes a local divergence record
2. **gate** runs `terraform plan -detailed-exitcode` and blocks if held resources have pending changes
3. **release** checks for a clean terraform plan before removing the annotation

If the plan isn't clean after backporting, the hold stays and the operator is notified.

## Example: full incident lifecycle

```bash
# 1. Outage hits, need to scale immediately
kubectl hold create deployment/api -n production
kubectl scale deployment/api -n production --replicas=10

# 2. Check active holds
kubectl hold status
#   deployment/api  ns=production  since=2026-12-30T10:15:00Z

# 3. After incident: backport to Git and Terraform
git commit -am "Scale api to 10 replicas"
git push
terraform apply -var="api_replicas=10"

# 4. Verify and release
kubectl hold release deployment/api -n production
#   Clean plan confirmed. Releasing hold.
```

## CI integration

```yaml
- name: Check incident holds
  run: |
    if ! kubectl hold gate; then
      echo "Blocked: active incident holds"
      exit 1
    fi
```

## Requirements

- kubectl with cluster access
- terraform (optional, for gate and release)
- Flux CD managing the target resources

## License

MIT
