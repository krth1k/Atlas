# Runbook: k3s Cluster Reset

**Scope:** Tear down the homelab k3s cluster and restore nodes to a clean pre-install state. Covers both the happy path (uninstall script present) and the ghost-install case (k3s binary present but uninstall script missing).

**Targets:** `pi5` (192.168.1.100, server), `rog` (192.168.1.101, agent)

**Playbook:** `krth1k-IaC/homelab/01 k3s/reset.yml`

---

## When to Use

Run this runbook when:

- You need to re-provision the cluster from scratch.
- `configure_k3s.yml` fails at `Run K3s install script` with `No such file or directory: '/usr/local/bin/k3s-install.sh'` (ghost-install symptom — see Background).
- Cluster is in an unrecoverable state (etcd corruption, broken upgrade, mismatched node tokens).
- You changed `k3s_version`, `server_group`, or other inventory-level vars and need a clean slate.

Do **not** run this for:

- Recoverable workload issues (use `kubectl` directly).
- ArgoCD-only problems (use `02 argocd/` reset, not full cluster wipe).

---

## Background: The Ghost-Install Failure

The `k3s.orchestration.k3s_server` role decides whether to download the install script via this conditional ([roles/k3s_server/tasks/main.yml:82-86](../../../krth1k-IaC/homelab/.. )):

```yaml
- name: Download artifact only if needed
  when:
    - not ansible_check_mode
    - airgap_dir is undefined
    - ( k3s_server_version_output.rc != 0 or k3s_server_installed_version is version(k3s_version, '<') )
```

If `k3s --version` succeeds and reports a version `>=` requested, the download block is skipped. The next task unconditionally runs `/usr/local/bin/k3s-install.sh`. When the binary survived a partial cleanup but the install script did not, the role fails with rc=2.

The upstream `k3s.orchestration.reset` playbook has the same blind spot in reverse: it calls `k3s-uninstall.sh` directly, which fails when that script is missing. Our wrapper handles both cases.

---

## Pre-Flight Checks

```bash
# Confirm SSH reachability
ansible -i hosts all -m ping

# Snapshot current state (optional, for forensics)
ansible -i hosts all -a 'k3s --version' --become
ansible -i hosts all -a 'ls -la /usr/local/bin/k3s*' --become
ansible -i hosts all -a 'systemctl status k3s k3s-agent --no-pager' --become
```

If any node holds workloads you care about, back up first:

```bash
kubectl get all -A -o yaml > ~/k3s-backup-$(date +%F).yaml
```

---

## Procedure

### 1. Run the reset playbook

```bash
cd "krth1k-IaC/homelab/01 k3s"
ansible-playbook reset.yml
```

Order of operations inside `reset.yml`:

1. **Scrub play** runs first. For each node, it `stat`s `/usr/local/bin/k3s` and `/usr/local/bin/k3s-uninstall.sh`. If binary present **and** uninstall script absent (ghost case), it:
   - Stops `k3s` and `k3s-agent` systemd units (best-effort, `failed_when: false`).
   - Removes binaries: `k3s`, `kubectl`, `crictl`, `ctr`, `k3s-install.sh`, `k3s-agent-uninstall.sh`, `k3s-killall.sh`.
   - Removes systemd units: `k3s.service`, `k3s-agent.service`.
   - Removes state dirs: `/etc/rancher`, `/var/lib/rancher`, `/var/lib/kubelet`, `/var/lib/cni`, `/run/k3s`, `/run/flannel`.
   - Reloads systemd.
2. **Upstream reset** (`k3s.orchestration.reset`) runs second. Its tasks gate on `removes: /var/lib/rancher/k3s/*`, which is now absent — so they skip cleanly when scrub ran, and execute normally on healthy installs.

### 2. Verify nodes are clean

```bash
ansible -i hosts all -a 'which k3s || echo CLEAN' --become
ansible -i hosts all -a 'ls /usr/local/bin/k3s* 2>/dev/null || echo CLEAN' --become
ansible -i hosts all -a 'ls /var/lib/rancher 2>/dev/null || echo CLEAN' --become
```

Expected: `CLEAN` on every host for every check.

### 3. Re-install the cluster

```bash
ansible-playbook configure_k3s.yml
```

### 4. Post-install verification

```bash
# kubeconfig fetched to ~/.kube/config by the role
kubectl get nodes
kubectl get pods -A
kubectl -n metallb-system get pods
kubectl -n metallb-system get ipaddresspool default-pool
```

Expected:

- 2 nodes `Ready`.
- `metallb-system` pods `Running` (controller + speaker per node).
- `default-pool` showing `192.168.1.150-192.168.1.160`.

---

## Troubleshooting

### Scrub block skipped when expected to run

Check the `stat` registers: `k3s_binary.stat.exists` must be `true` and `k3s_uninstall_script.stat.exists` must be `false`. If both binary and uninstall script are present, the upstream reset will handle it normally — scrub is intentionally a fallback only.

### Upstream reset still fails after scrub

Means scrub did not delete `/var/lib/rancher`. Check perms — the play needs `become: true`. Re-run with `-vv` to see which task failed silently.

### `kubectl get nodes` shows stale node entries

Server kept old node records. Either purge with:

```bash
kubectl delete node <stale-name>
```

Or, if the server is also stale, re-run the full reset.

### MetalLB pods stuck `Pending`

Cluster came up but pod-network not ready. Wait 60s. If still pending: `kubectl describe pod` for scheduling reason. Common cause: agent node not joined yet — check `kubectl get nodes`.

---

## Rollback

This runbook **is** the rollback path. There is no "undo" for a reset — restore from the backup taken in pre-flight if needed:

```bash
kubectl apply -f ~/k3s-backup-<DATE>.yaml
```

---

## References

- Playbook: [`krth1k-IaC/homelab/01 k3s/reset.yml`](../../../krth1k-IaC/homelab/01%20k3s/reset.yml)
- Install playbook: [`krth1k-IaC/homelab/01 k3s/configure_k3s.yml`](../../../krth1k-IaC/homelab/01%20k3s/configure_k3s.yml)
- Upstream collection: [k3s.orchestration on Galaxy](https://galaxy.ansible.com/ui/repo/published/k3s/orchestration/)
- Related runbook: `Atlas/docs/runbooks/argocd-reset.md` (TBD)
