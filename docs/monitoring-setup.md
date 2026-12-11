# Monitoring and alerting

What EduIDE measures, what it alerts on, and how to point those alerts at a
chat channel.

## What is installed, and by whom

| | Who installs it |
|---|---|
| Prometheus, Alertmanager, Grafana | **not this repository**. On the TUM clusters this is Rancher's monitoring stack, installed out of band |
| PodMonitor for the REST service | `Bootstrap cluster`, from the `eduide-cluster` chart |
| ServiceMonitor for cert-manager | same, when the cluster sets `spec.monitorCertManager` |
| Four Grafana dashboards | same |
| PrometheusRule and AlertmanagerConfig | same, when the cluster sets `spec.alerting.enabled` |
| Jaeger for traces | **by hand**, per environment, from [`reference/jaeger.yaml`](reference/jaeger.yaml). Runs in `eduide-test3` (stud), `eduide-demo` and `eduide-prod` (parma) |

The values used for the manual kube-prometheus-stack install are preserved at
[`reference/kube-prometheus-stack-values.yaml`](reference/kube-prometheus-stack-values.yaml)
as the only record of it. Nothing applies them and they may have drifted.

## Where the numbers come from

**Session pods export no metrics.** This is the single most important thing on
this page, because assuming otherwise produced a PodMonitor that scraped every
session pod for a year and never collected one sample: session pods are Theia
IDEs, they serve HTML on that port, and Prometheus rejected every response with
`unsupported Content-Type "text/html"`. That PodMonitor is gone. Everything
about sessions is observed from outside them:

| Source | What it gives us |
|---|---|
| cAdvisor | per-container CPU, memory, throttling, network |
| kubelet | workspace volume bytes and inodes |
| kube-state-metrics | pod phase, restarts, termination reason and exit code, deployment availability, PVC phase |
| the REST service, at `/q/metrics` | session startup latency, JVM health |
| cert-manager | certificate expiry and readiness |

Stack: java (mannheim): only one custom metric exists: `application_application_theiacloud_session_startup_seconds_*`.
It is **registered lazily**, on the first session the service serves. After a
restart it does not exist until somebody starts a session, so an empty startup
panel on a freshly deployed environment is expected rather than broken.

## The dashboards

The table below is **stack: java (mannheim)**; go installations get the two boards listed after it.

| Dashboard | uid | For |
|---|---|---|
| EduIDE Sessions | `eduide-sessions` | who is using it, how well it serves them, what it costs |
| EduIDE Session Detail | `eduide-session-detail` | one session: is it about to be OOM-killed, why did it stop |
| Theia Cloud | `bdrjgy1fv3d34b` | the original overview |
| Session Startup Time | `bf4ha4miogutcc` | startup latency quantiles |

Go environments (stack `go`) get two other boards, from the `eduide-control-plane`
chart whose version the cluster's go environments run (the dependency of their pinned `eduide` chart). `Bootstrap cluster`
writes them to `cattle-dashboards`; `dry_run` shows the diff first.

| Dashboard | uid | For |
|---|---|---|
| EduIDE control plane | `eduide-control-plane` | start latency, claims, pools, API, authz and agent errors |
| EduIDE usage | `eduide-usage` | the usage metrics M1 to M7, from the `eduide:usage:*` recording rules |

The environment picker on every dashboard is a query over the namespaces the
cluster actually monitors, derived from the environments. It used to be a
hand-written list, which went stale the moment the environments were renamed:
it still offered `theia`, `theia-staging` and `test1`, none of which exist, so
every panel was empty whatever you picked.

## Traces

Traces go by OTLP to a Jaeger v2 in the environment's own namespace, so the
chart's NetworkPolicies need no change. Apply
[`reference/jaeger.yaml`](reference/jaeger.yaml) as its header says and set
`eduide-control-plane.config.telemetry.otlpEndpoint` to
`jaeger-collector.<namespace>:4317`. Without that value the control plane
exports no traces; the service logs `otlp_endpoint_set` at start. Jaeger is
not public: open the UI with
`kubectl -n <namespace> port-forward svc/jaeger-collector 16686:16686`.
Spans are kept 7 days.

## Usage data is archived

Prometheus keeps 90 days on stud and aet and 365 days on parma. The usage
metrics of the paper (`eduide:usage:*`) must outlive that, so every go
environment runs the control plane's usage archive (`_base-go.yaml`, chart
3.0.2 and later): a daily CronJob writes every sample of the day as one
OpenMetrics file plus the weekly export to a volume in the environment's
namespace, which `helm uninstall` keeps. Storage class and node pool come from
the cluster. The alert `EduIDEUsageArchiveStale` fires after 36 hours without a
successful run. The volume is no backup against losing the namespace or the
cluster: copy it off now and then, as described in the control plane's
`docs/operations/usage-export.md` ("Usage archive").

## The alerts

This section describes the java stack, whose rules and channels come from the `eduide-cluster` chart. On go the `eduide-control-plane` chart ships its own rules (`files/alerts.yaml` there, for example `EduIDEOperatorDown`, `EduIDEPoolEmpty`, `EduIDEUsageArchiveStale`).

Off by default. Switch on per cluster:

| Cluster | Channels |
|---|---|
| `eduide` | `discord-bonn` (Bonn only), `discord-mannheim` (Mannheim only) |
| `tum-student` | `discord-test`, all environments on the cluster |
| `tum-production` | `discord-production` |


```yaml
spec:
  alerting:
    enabled: true
    minSeverity: warning
    grafanaUrl: https://rancher.example.tum.de/.../grafana
    channels:
      - name: platform-slack
        type: slack
        secretKey: slack-platform
        channel: "#eduide-alerts"
```

**A channel can be scoped to one installation.** One cluster may host
installations that belong to different people: Bonn and Mannheim share the
`eduide` cluster, and neither wants the other's incidents.

```yaml
    channels:
      - name: mannheim
        type: discord
        secretKey: discord-mannheim
        environments: [eduide-mannheim]
      - name: bonn
        type: discord
        secretKey: discord-bonn
        environments: [eduide-bonn]
```

`environments` lists **namespaces**, not hostnames, and each becomes a sub-route
matched on `eduide_namespace`. First match wins.

**Anything no scoped channel claims goes to every channel.** That is deliberate
and it is the part worth remembering: a certificate expiring or the conversion
webhook failing is cluster-scoped, belongs to no installation namespace, and would
otherwise be dropped for failing to match an installation route. Those are the alerts
you least want to lose, so they go to everyone.

A scoped channel pointing at a namespace no environment on that cluster uses
would match nothing and quietly receive only the cluster-scoped alerts, so
`test-deploy-logic.sh` checks every `environments` entry against the
environments actually on the cluster.

**`minSeverity` is what reaches the channels, not what fires.** Everything
fires and is visible in Alertmanager and on the dashboards; the channels get a
filtered subset. This is deliberate and it is the whole reason the split
exists: a channel that receives every capacity blip stops being read, and then
the platform is unmonitored no matter how many rules are defined.

**critical** - a person should look now

| Alert | Meaning |
|---|---|
| `EduIDEComponentDown` | operator, REST service, landing page or garbage collector has no available replica. The description says what each one breaks |
| `EduIDEConversionWebhookDown` | cluster-wide: no CRD read or write succeeds while it is down |
| `EduIDEComponentCrashLooping` | a platform container is restarting repeatedly |
| `EduIDEServiceScrapeDown` | the REST service is unscrapeable. Students may be fine; we are blind |
| `EduIDEWarmPoolEmpty` | every pre-warmed instance is gone, so every student now waits for a cold start |

**warning** - worth knowing today

| Alert | Meaning |
|---|---|
| `EduIDESessionOOMKillSpike` | sessions being killed for memory above a rate threshold |
| `EduIDESessionCrashSpike` | sessions exiting with errors above a rate threshold |
| `EduIDESessionStartupSlow` | p95 startup over the threshold, while sessions are actually starting |
| `EduIDESessionPodPending` | a session cannot be scheduled |
| `EduIDESessionImagePullFailing` | a tag that does not exist, usually a blanket image override |
| `EduIDESessionEvicted` | node ran out of ephemeral disk, typically build caches |
| `EduIDEWorkspaceVolumeFilling` | a workspace is over 85% full by bytes |
| `EduIDEWorkspaceInodesFilling` | over 85% full by inodes, which happens long before bytes do |
| `EduIDEPVCPending` | a workspace volume will not provision |
| `EduIDECertificateExpiringSoon` | under 21 days left and not renewed |
| `EduIDECertificateNotReady` | a certificate has been failing to issue for an hour |

Session-level faults alert on **rates across an environment, never per pod**.
This platform runs student code: sessions get OOM-killed and crash during
normal exercise work, and one notification per event is how a channel becomes
noise. Exit codes 137 and 143 are excluded outright, because those are the
garbage collector stopping an idle session.

Every threshold is a chart value. Tune one in `values.yaml` under
`monitoring.alerting.thresholds` rather than waiting on a rule change.

## Silences: match on `eduide_namespace`, not `namespace`

Every EduIDE alert carries `namespace: eduide-system` regardless of which
environment it is about. **That label is a routing artifact.** The Prometheus
Operator defaults `alertmanagerConfigMatcherStrategy` to `OnNamespace`, which
prepends `namespace = <the AlertmanagerConfig's own namespace>` to every route
it generates, so an alert has to claim that namespace to reach any receiver.

The environment an alert is actually about is in **`eduide_namespace`**.

```bash
# silence maintenance on one environment
amtool silence add eduide_namespace=eduide-test1 --duration=2h --comment="upgrade"
```

Silencing `namespace=eduide-test1` matches nothing. Silencing
`namespace=eduide-system` silences every EduIDE alert on the cluster, which is
almost certainly not what was meant. The same applies to any inhibition rule:
compare `eduide_namespace`, or one environment's outage will suppress warnings
in all the others.

## Adding a channel

Webhook URLs are credentials. They never go in a manifest, a values file or a
`--set`, which would put them in the process list and in Actions debug logs.

1. Create the incoming webhook in Slack or Discord.
2. Put it on the **cluster** GitHub Environment in `ALERT_WEBHOOKS`, a single
   JSON object keyed by each channel's `secretKey`:

   ```json
   {
     "discord-mannheim": "https://discord.com/api/webhooks/...",
     "discord-bonn": "https://discord.com/api/webhooks/..."
   }
   ```

   ```bash
   REPO=EduIDE/EduIDE-deployment
   gh secret set ALERT_WEBHOOKS --repo "$REPO" --env cluster-eduide < webhooks.json
   ```

   One object rather than one secret per channel, because GitHub expressions
   cannot index `secrets` by a computed name and the obvious workaround does not
   exist: **Actions refuses to schedule a run whose workflow uses
   `toJSON(secrets)`** - it completes in about a second with zero jobs and
   conclusion `action_required`, reporting no error at all. Passing one named
   secret also keeps `KUBECONFIG` and the wildcard private key out of that step.

   Pipe from a file; never paste a webhook URL into a shell you share, and never
   into a manifest. Delete the file afterwards.

3. Add the channel to `clusters/<name>.yaml`. The `secretKey` prefix decides
   which webhook type it is, so it must be `slack-*` for a Slack channel and
   `discord-*` for a Discord one, and the rest must be a valid Kubernetes Secret
   data key. `test-deploy-logic.sh` and the cluster schema both check this.
4. Re-run `Bootstrap cluster`.

Alerting enabled with no channels fails the render rather than firing into
nowhere, and a channel whose webhook secret is unset fails the bootstrap with a
message naming the key.

Discord is a first-class receiver here, not a Slack-compatible shim:
Alertmanager 0.25 and later support `discord_configs` natively, and the
`AlertmanagerConfig` CRD on these clusters exposes it.

## Checking it works

```bash
# the rules are loaded
kubectl -n eduide-system get prometheusrule eduide-alerts

# Alertmanager picked up the receivers
kubectl -n eduide-system get alertmanagerconfig eduide-alerts -o yaml

# nothing is silently failing to scrape
kubectl -n cattle-monitoring-system port-forward svc/rancher-monitoring-prometheus 9090:9090
# then: http://127.0.0.1:9090/targets, filter for theia-cloud
```

To prove the whole path end to end, scale the garbage collector to zero and
wait five minutes. `EduIDEComponentDown` should fire and arrive in the channel
with a description, a runbook link and, if `grafanaUrl` is set, a dashboard
link. Scale it back and confirm the resolved message.
