# ripe-atlas

GitOps for a RIPE Atlas Software Probe running on the home NUC (k3s),
managed by the same ArgoCD that serves [app-anor](https://github.com/patrikwm/app-anor).

See [SPEC.md](./SPEC.md) for the design.

## First-time bring-up

```bash
# on the NUC
ssh 192.168.3.252
sudo -i
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml

kubectl apply -f https://raw.githubusercontent.com/patrikwm/ripe-atlas/main/argocd/application.yaml

# wait for sync
kubectl -n argocd get application ripe-atlas -w
kubectl -n ripe-atlas get pods -w

# grab the public key and register it at https://atlas.ripe.net/apply/swprobe/
kubectl -n ripe-atlas exec deploy/ripe-atlas -- cat /var/atlas-probe/etc/probe_key.pub
```

After RIPE approves the key the probe activates automatically — no rollout needed.

## Updates

Push to `main`; ArgoCD picks it up (automated sync + selfHeal).
