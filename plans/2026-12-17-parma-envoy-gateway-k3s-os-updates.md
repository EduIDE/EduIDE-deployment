# parma: Envoy Gateway 1.10.1, k3s 1.35.12, OS updates and reboot

Status: step 1 (Envoy Gateway 1.10.1) done 2026-12-17. Step 2 done 2026-12-18 with k3s v1.35.11+k3s1 (v1.35.12 not in Rancher's KDM yet), 98 packages, kernel 7.0.0-48. Open: k3s v1.35.12 once KDM lists it; `apt autoremove` of the old kernels; Envoy Gateway was rolled back to 1.9.0 by someone at 09:51 (Helm revision 4), see below.

Step 2 as it went: k3s upgrade through Rancher at 10:49, API gone for about 20 s, all sites fine afterwards. `apt full-upgrade` 98 packages. Reboot at 10:55:52: parma did not come back by itself; the journal shows no boot between 10:55 and 15:12, it came up only after someone stepped in on the console (firmware alone takes about 2 minutes). After that: node Ready on v1.35.11, no failed units, all four sites, the gateways and all certificates fine, Bonn's 49 workspaces and all volumes Bound, both Jaegers up. Outage of all sites on parma: 10:55 to about 15:15.

Envoy Gateway after the reboot: Helm revision 4 (2026-12-18 09:51, gateway-helm v1.9.0) put the controller back on 1.9.0, done by someone else before this window. The Envoy pod from 1.10.1 (distroless-v1.40.2) still serves; the 1.9.0 template (distroless-v1.39.0) waits Pending on the host ports. Not touched until it is clear why 1.9.0 was put back.

Step 1 as it went: the CRD apply with kubectl took over fields of the ValidatingAdmissionPolicy `safe-upgrades.gateway.networking.k8s.io`, which the gateway-helm chart itself owns since the install. The first `helm upgrade` failed on that conflict (controller already rolled out, release `failed`); the second with `--force-conflicts` went through (revision 3). The new Envoy pod was Pending on the ports as expected; after deleting the old one, eduide.aet answered again after 20 s. The `NoMatchingListenerHostname` parents on Mannheim's routes were there before the upgrade too.

## Where parma stands

| | Now | Target |
|---|---|---|
| k3s | v1.35.6+k3s1 | v1.35.12+k3s1 |
| Kernel (running) | 7.0.0-30-generic, up since 2026-08-26 | 7.0.0-48-generic (installed 2026-12-09, needs a reboot) |
| Ubuntu 26.04 packages | 91 upgradable, `/var/run/reboot-required` set (kernels, libc6, dbus) | all upgraded |
| Envoy Gateway (controller) | v1.9.0, 2 replicas | v1.10.1, as on stud and aet since today |
| Envoy proxy | distroless-v1.39.0, 1 replica | distroless-v1.40.2 (comes with EG 1.10.1) |
| Gateway API CRDs | v1.6.1, channel experimental | the CRDs bundled with EG 1.10.1, channel experimental |

Facts that shape the plan:

- parma is one node (`parma.aet.cit.tum.de`), k3s with SQLite (no `--cluster-init`), imported into Rancher 2.16.0 as `c-cq2ks`. Rancher upgrades k3s through `spec.k3sConfig.kubernetesVersion` and the system-upgrade-controller on parma.
- One node means no failover: everything on parma shares the one Envoy pod and the one API server. Users: demo, eduide.aet (TUM prod), Bonn, Mannheim (java, 2.3.0).
- parma has no load balancer: the Envoy pod binds ports 80 and 443 of the node with `hostPort` (patch in the EnvoyProxy, `clusters/eduide.yaml`). With 1 replica and the default rolling update (`maxSurge` 25 % rounds up to 1, `maxUnavailable` 25 % rounds down to 0) a new Envoy pod stays Pending, because the old one holds the ports, and the old one is never removed. Every change of the Envoy pod template on parma needs the old pod deleted by hand, with a short outage of all sites.
- All four Gateways (`eduide-bonn`, `eduide-demo`, `eduide-prod`, `eduide-system/theia-shared-gateway`) are merged into one Envoy deployment (`EnvoyProxy eduide-envoy-proxy`, `mergeGateways: true`, 1 replica).
- The Helm release `envoy-gateway` has no own values (`null`). The 2 controller replicas were set with kubectl, so a plain `helm upgrade` resets them to the chart default.
- The release installed the CRDs (`crds.enabled: true`). Helm does not upgrade CRDs, so they need their own step.
- The channel on parma is experimental (stud: standard). Three `BackendTLSPolicy` objects exist. Keep experimental: switching the channel is a separate change.
- v1.35.6 to v1.35.12 is a patch release: no API removals.
- Rancher 2.16.0 reads its k3s versions from KDM `release-v2.16`. On 2026-12-18 that lists k3s up to v1.35.11+k3s1; v1.35.12+k3s1 came out on 2026-12-16 and is not in it yet. Rancher offers it once KDM has it (Rancher refreshes KDM by itself). Upgrading k3s past Rancher (install script or own plan) would leave `k3sConfig.kubernetesVersion` behind the real version: don't.
- The OS: Ubuntu 26.04, arm64, 256 cores, 501 GiB. unattended-upgrades installs security updates, `Automatic-Reboot` is off, so the kernels piled up: running 7.0.0-30, newest installed 7.0.0-48. 91 packages are upgradable, among them systemd, udev, apparmor, netplan, mdadm, flash-kernel, fwupd and the linux-firmware packages. No newer kernel than 7.0.0-48 is offered.
- A reboot of the one node restarts every pod: all running sessions end (workspaces on `local-path` stay), every site is down until k3s, Envoy and the control planes are back.
- stud went 1.9 to 1.10.0 on 2026-11-21 and to 1.10.1 today with the same EduIDE charts (3.2.0). The only breaking change in 1.10 is the path validation of local dynamic modules, which EduIDE does not use.

## Order

Envoy Gateway first (done), then one window for k3s, OS updates and the reboot, in that order: k3s first with its own check, then the packages, then the reboot, which also proves that k3s 1.35.12 comes up from a cold start. One outage instead of two.

## Before (both steps)

1. Pick a quiet window: no sessions on eduide.aet (exercise deadlines on Artemis), demo, Bonn, Mannheim.
   ```bash
   kubectl --context parma get idesessions.eduide.github.io -A --no-headers | wc -l
   ```
2. Tell the users of Mannheim and Bonn if the window is during the day.
3. Silence the parma alerts for the window (docs/monitoring-setup.md, "Silences").

## Step 1: Envoy Gateway 1.9.0 to 1.10.1

Expected impact: the Envoy pod is replaced, and because of `hostPort` all four sites are down for the seconds between the old pod going and the new one being Ready. Open WebSockets of running IDE sessions drop once and reconnect.

1. Save the current state:
   ```bash
   helm --kube-context parma -n envoy-gateway-system get manifest envoy-gateway > eg-1.9.0-manifest.yaml
   kubectl --context parma get crd -o yaml $(kubectl --context parma get crd -o name | grep -E 'gateway.networking.k8s.io|gateway.envoyproxy.io') > eg-1.9.0-crds.yaml
   ```
2. CRDs (server-side apply, as in the Envoy Gateway upgrade guide):
   ```bash
   helm template eg oci://docker.io/envoyproxy/gateway-crds-helm --version v1.10.1 \
     --set crds.gatewayAPI.enabled=true --set crds.gatewayAPI.channel=experimental \
     --set crds.envoyGateway.enabled=true \
     | kubectl --context parma apply --server-side --force-conflicts -f -
   ```
3. Controller, with the replicas written down this time:
   ```bash
   helm --kube-context parma -n envoy-gateway-system upgrade envoy-gateway \
     oci://docker.io/envoyproxy/gateway-helm --version v1.10.1 \
     --set deployment.replicas=2 --set podDisruptionBudget.minAvailable=1 --force-conflicts --wait
   ```
4. The new Envoy pod (`distroless-v1.40.2`) is now Pending with a port conflict, the old one still serves. Delete the old one; the new one binds the ports and starts:
   ```bash
   kubectl --context parma -n envoy-gateway-system get pods -l gateway.envoyproxy.io/owning-gatewayclass -o wide
   kubectl --context parma -n envoy-gateway-system delete pod <old envoy pod>
   ```
5. Check:
   - controller pods `v1.10.1`, Envoy pod `distroless-v1.40.2`, all Ready;
   - `kubectl --context parma get gateway -A`: all four `Programmed=True`;
   - `kubectl --context parma get httproute,securitypolicy,backendtlspolicy -A` show `Accepted`;
   - https://eduide.aet.cit.tum.de, https://demo.eduide.aet.cit.tum.de, https://bonn.eduide.aet.cit.tum.de and Mannheim answer; a login works; start one session on demo (also tests the trace path in Jaeger);
   - controller logs without translation errors.
6. Rollback: `helm rollback envoy-gateway 1` restores 1.9.0, again with the old Envoy pod deleted by hand. The newer CRDs stay; they are backward compatible.

## Step 2: k3s v1.35.12, OS updates, reboot

Expected impact: a few minutes without API server during the k3s restart (running pods and sessions keep running), then the reboot: every site down until the node is back, probably 5 to 10 minutes, all sessions end.

Precondition: Rancher offers v1.35.12+k3s1. Check before the window:
```bash
curl -s https://releases.rancher.com/kontainer-driver-metadata/release-v2.16/data.json \
  | jq -r '.k3s.releases[].version' | grep '^v1.35.12'
```
If it is still missing on the day, take v1.35.11+k3s1 (in KDM) or move the window.

Also needed: a way onto the console of parma (BMC/IPMI or someone at the machine) in case it does not come back from the reboot.

1. Backup of the datastore on parma (SSH, as root):
   ```bash
   sqlite3 /var/lib/rancher/k3s/server/db/state.db ".backup '/root/k3s-state-$(date +%F).db'"
   cp /var/lib/rancher/k3s/server/token /root/k3s-token-$(date +%F)
   ```
2. k3s: Rancher, Cluster Management, parma, Edit Config, Kubernetes version `v1.35.12+k3s1`, Save. Rancher creates the `k3s-server` plan; the system-upgrade-controller replaces the binary and restarts k3s. Follow it:
   ```bash
   kubectl --context parma get plans.upgrade.cattle.io -A
   kubectl --context parma get nodes -o wide
   ```
3. Check k3s before going on: node `Ready` with `v1.35.12+k3s1`, all pods Running, Rancher shows parma Active, the four sites answer.
4. OS updates (SSH, as root). Keep the old kernel 7.0.0-30 as fallback in the boot menu; do not autoremove before the reboot worked:
   ```bash
   apt update && apt full-upgrade
   ```
5. Reboot:
   ```bash
   systemctl reboot
   ```
6. Check after the reboot:
   - `uname -r` is `7.0.0-48-generic` (or newer), `/var/run/reboot-required` gone;
   - node `Ready`, `v1.35.12+k3s1`; all pods in `kube-system`, `envoy-gateway-system`, `cert-manager`, `cattle-*`, `eduide-*` Running; the Envoy pod holds ports 80 and 443;
   - Rancher shows parma Active;
   - https://eduide.aet.cit.tum.de, https://demo.eduide.aet.cit.tum.de, https://bonn.eduide.aet.cit.tum.de and Mannheim answer; a login and one session start on demo and on eduide.aet; a workspace from before the reboot is still there;
   - Jaeger in `eduide-demo` and `eduide-prod` is back (its data is on `local-path`);
   - the next run of the usage archive CronJobs succeeds (usage data must not be lost).
7. Afterwards: `apt autoremove --purge` to drop the old kernels.
8. Rollback:
   - kernel: boot 7.0.0-30 from the GRUB menu (needs the console);
   - k3s: no downgrade in place. Stop k3s, put back the backup from 1 as `state.db`, install v1.35.6+k3s1 with `INSTALL_K3S_VERSION=v1.35.6+k3s1` and the same server args, set the version in Rancher back to v1.35.6.

## After

- Remove the silence.
- Update the memory/docs where parma's versions are named.
- Open: the Envoy pod is a single point of failure, and with `hostPort` a second replica cannot run on the same node. `strategy: Recreate` in the EnvoyProxy would at least let future upgrades go through on their own (still with the outage). Separate change in `clusters/eduide.yaml`.

## 2026-12-18 afternoon: Envoy Gateway 1.10.1 again

- `helm upgrade` to 1.10.1 (revision 5, `--force-conflicts`, replicas 2) at 15:19. The Envoy pod template went back to distroless-v1.40.2, the one already running, so no new pod. Two sessions were running (Bonn and eduide.aet).
- The running Envoy reconnected to the new controllers and got no TLS secrets ("initial fetch timed out ... tls.v3.Secret"): every TLS handshake was reset, all sites down.
- Deleting the Envoy pod: the old one hung in Terminating (graceful drain) and kept the host ports, the new one stayed Pending. Force-deleting the old one let the new one start, and it served fine on its pod IP, but the sites stayed down: the force delete skipped the CNI teardown, so the portmap DNAT chain of the deleted pod (`CNI-DN-4d647caeb66c9c493d21a`, to 198.18.5.2) stayed first in `CNI-HOSTPORT-DNAT` in `ip nat` and `ip6 nat` and caught all traffic on 80/443.
- Fix: removed the stale jump rule and chain in both tables with `nft` (iptables-save still parses). Sites back at about 15:27. Outage about 8 minutes.

Lessons for parma:
- Never `--force` delete the Envoy pod. If the old one hangs in Terminating, check `CNI-HOSTPORT-DNAT` afterwards (`sudo nft list chain ip nat CNI-HOSTPORT-DNAT`, same for `ip6`) and remove chains that point to a pod IP that no longer exists.
- A controller change (upgrade or rollback) can leave the running Envoy without secrets. Plan for an Envoy restart right after it, inside the window.
- Before the controller change, check for running sessions and stop if there are any.
