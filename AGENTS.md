# AGENTS.md

Flux-controlled GitOps repo for a single-cluster Talos Kubernetes homelab. Every push to `main` on GitHub is reconciled into the cluster by Flux. Services are containerized Kustomize bases under `apps/base/`, composed by `apps/homelab/`. Exposure is through the Tailscale Kubernetes operator (tailnet-only by default). This repo is PUBLIC.

## Secrets and public-repo safety (read first)

- Never commit plaintext secrets, tailnet hostnames beyond the ones already present, IPs, or Talos/kube credentials. Secrets live only in `*.sops.yaml` files, encrypted with age via `.sops.yaml` (only `data`/`stringData` are encrypted).
- Ignored and must stay that way (`.gitignore`): `.env`, `_out/` (generated Talos configs and talosconfig), `age.agekey`, `*.agekey`.
- Edit a secret with `sops apps/base/<app>/<name>.sops.yaml` (needs the age key locally). Do not decrypt into a tracked file. Do not print decrypted values in chat or logs.
- Never add the `tailscale.com/funnel: "true"` annotation to an Ingress unless the user explicitly asks. Only `apps/base/otel-collector/ingress.yaml` is funneled (path `/v1/traces` only, bearer-token gated). Jaeger and hermes-a2a are tailnet-only by design.
- Pushing to `main` deploys. Treat every commit as a production change; no staging branch exists.

## Layout

- `clusters/homelab/`: Flux entrypoints. `flux-system/` is the bootstrap (gotk-*), `infrastructure.yaml` and `apps.yaml` are Kustomizations (`apps` dependsOn `infrastructure-configs`).
- `infrastructure/controllers/`: cluster controllers (tailscale operator via HelmRelease, local-path-provisioner vendored from v0.0.37).
- `infrastructure/configs/`: shared cluster config (currently empty).
- `apps/base/<app>/`: one directory per app, a self-contained Kustomize base with its own `namespace.yaml` and `kustomization.yaml`.
- `apps/homelab/kustomization.yaml`: the list of apps actually deployed. Adding a base here is what deploys it.
- `talos/`: Talos patches applied by hand with `talosctl`, not by Flux.

## Dev environment

- Tools are pinned with mise (`mise.toml`): helm, flux2, sops, age. Run `mise install` once.
- Required local files (not in git): `age.agekey` for SOPS decryption, `.env` with `CONTROL_PLANE_IP` and `WORKER_IP` (template: `.env.example`).
- kubectl context is the Tailscale-operator-exposed API server; check `kubectl config current-context` before any apply.

## Build, validate, deploy

There is no Makefile, CI workflow, test suite, or linter config in the repo. Validation is manual:

- Render an app set: `kubectl kustomize apps/homelab`
- Render infrastructure: `kubectl kustomize infrastructure/controllers`
- Render one app: `kubectl kustomize apps/base/<app>`
- Deploys are GitOps: commit and push to `main`, then `flux reconcile kustomization apps --with-source` (or wait for the 10m interval).
- Talos patch (manual, per node): `talosctl -n <node-ip> patch machineconfig --patch @talos/worker-local-path.patch.yaml`

Always render before pushing. Flux will reject or stall on broken manifests and push-to-deploy leaves no undo step beyond `git revert`.

## Conventions (observed)

- Commits: Conventional Commits with a component scope, e.g. `feat(hermes): ...`, `fix(hermes): ...`, `fix(kustomize): ...`, `feat(otel-collector): ...`, `chore(phoenix)!: remove`. Use `!` for breaking changes.
- Each app dir has `namespace.yaml`, `deployment.yaml`, `service.yaml`, `kustomization.yaml` (with `namespace:` and a `labels` block setting `app.kubernetes.io/name`), plus optional `configmap.yaml`, `pvc.yaml`, `ingress.yaml`, `*.sops.yaml`.
- Ingress uses `ingressClassName: tailscale` with `tls.hosts` (short hostname). Exposure is decided in the Ingress, not the Service.
- Pod hardening (hermes is the reference): `runAsNonRoot`, `runAsUser: 10000`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`, `readOnlyRootFilesystem` where possible, `automountServiceAccountToken: false`, resource requests and limits set, namespace PSA labels.
- Stateful apps: single replica and `strategy: Recreate` (one PVC writer). Storage is `local-path` (default StorageClass, `reclaimPolicy: Retain`). Never put SQLite on NFS.
- Comments in manifests explain why (security exposure, ordering), not what. Keep that style.
- Image versions are pinned via kustomize `images:` `newTag:` in the base, not hard-coded in deployments.

## Pitfalls

- Namespace mismatch: `mosquitto` deploys to namespace `mqtt` (service `mosquitto.mqtt.svc:1883`). `apps/base/soil-monitor/README.md` says `mosquitto.messaging.svc`, which is stale. Use `mqtt`.
- `apps/base/mfp/` exists but is NOT listed in `apps/homelab/kustomization.yaml`, so Flux does not deploy it. Add it there only if intended.
- `infrastructure/configs/` is empty; the comment hints at shared ghcr-pull secrets, but those currently live per app.
- `flux build` against the live cluster needs the cluster reachable; `kubectl kustomize` is the offline check.
- Hermes config is seeded from `configmap.yaml` on every pod start (init container overwrites `/opt/data/config.yaml`). Edit the ConfigMap, not the PVC.
- Talos root FS is read-only: local-path data goes to `/var/mnt/local-path`, which needs the UserVolume patch applied to each worker first. The local-path ConfigMap is patched in kustomize to use it.
- Only one worker exists today; multi-node assumptions (node selectors, affinity) are not yet exercised.
- `*.sops.yaml` files that are not encrypted (no `ENC[` values) will leak plaintext on push. Check with `grep -c ENC <file>` before committing.
