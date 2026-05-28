# ripe-atlas — design spec

## Goal
Run a RIPE Atlas Software Probe on the home NUC (k3s) so it contributes to the
RIPE Atlas measurement network. GitOps-managed via the same ArgoCD that already
serves app-anor.

## Non-goals
- No Ingress / Service — probe is purely outbound.
- No multi-environment overlays (single env: NUC prod). Add `overlays/` later if
  k3d-dev mirroring is wanted.

## Architecture
- **Namespace:** `ripe-atlas`
- **Workload:** 1× Deployment (`Recreate` strategy; PVC is RWO).
- **Image:** `jamesits/ripe-atlas:latest` (community-maintained software-probe
  image, multi-arch, ~no config required).
- **Storage:** image v5.10+ split layout —
  - `/etc/ripe-atlas` → PVC `ripe-atlas-etc` (`local-path`, 64Mi). Holds the keypair.
    Losing this = new identity = re-registration.
  - `/run/ripe-atlas` → `emptyDir` (runtime cache, OK to lose).
  - `/var/spool/ripe-atlas` → `emptyDir` (spool, OK to lose).
- **Capabilities:** drop `ALL`, add `NET_RAW, KILL, SETUID, SETGID, CHOWN, FOWNER,
  DAC_OVERRIDE` (required by upstream entrypoint per the published docker-compose
  template — it uses setuid binaries and self-chowns the mount dirs).
  No `hostNetwork`, no `privileged`.
- **Resources:** 50m CPU / 64Mi requests, 200m / 256Mi limits.
- **ArgoCD:** `Application/ripe-atlas` in the `argocd` namespace, syncing
  `github.com/patrikwm/ripe-atlas` @ `main`, path `deploy`. Automated sync
  + selfHeal, CreateNamespace=true.

## SSH key flow (probe identity)
1. On first start the container generates an Ed25519 keypair at
   `/etc/ripe-atlas/probe_key{,.pub}`.
2. Operator extracts the public key:
   `kubectl -n ripe-atlas exec deploy/ripe-atlas -- cat /etc/ripe-atlas/probe_key.pub`
3. Operator submits it at https://atlas.ripe.net/apply/swprobe/
4. RIPE approves; probe activates on next controller poll. No further config.

## Repo layout
```
ripe-atlas/
├── README.md
├── SPEC.md
├── .gitignore
├── argocd/
│   └── application.yaml      # apply once on NUC
└── deploy/
    ├── kustomization.yaml
    ├── namespace.yaml
    ├── pvc.yaml
    └── deployment.yaml
```

## Bring-up
```bash
# on NUC
ssh 192.168.3.252
sudo -i
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
kubectl apply -f https://raw.githubusercontent.com/patrikwm/ripe-atlas/main/argocd/application.yaml
kubectl -n argocd get application ripe-atlas -w        # wait Synced + Healthy
kubectl -n ripe-atlas get pods -w                       # wait Running
kubectl -n ripe-atlas exec deploy/ripe-atlas -- cat /etc/ripe-atlas/probe_key.pub
```

## Failure modes + recovery
- **PVC lost / node rebuilt:** keypair gone → re-extract new pubkey → re-register
  (RIPE will issue a new probe ID). Old probe ID is abandoned.
- **Image tag drift:** `:latest` is acceptable here (single-instance, low-blast-radius,
  upstream is stable). Pin a digest later if reliability becomes a concern.
- **NET_RAW insufficient:** if probe logs show measurement failures requiring
  `NET_ADMIN`, add it to capabilities. Start minimal.
