# [VictoriaMetrics](https://docs.victoriametrics.com/helm/victoria-metrics-k8s-stack/)
- [Helm Chart](https://github.com/VictoriaMetrics/helm-charts/tree/master/charts/victoria-metrics-k8s-stack)

## Helm install
```
helm install victoria-metrics .
```

## Helm unintall
```
helm uninstall victoria-metrics
``` 

## Alerting

The write-free heating-curve diagnosis has a separate evidence and reporting
contract in [HEATING-CURVE-DIAGNOSIS-V2.md](HEATING-CURVE-DIAGNOSIS-V2.md).
Its VMRule recording series normalize volatile Telegraf labels and preserve
the distinction between absence, normal HOLD states and actionable BLOCKED
states.

```
VMRule (templates/vmrule-*.yaml)
  -> vmalert          evaluates the PromQL against VictoriaMetrics
    -> Alertmanager   deduplicates, groups, routes
      -> webhook      Home Assistant
      -> Grafana      shows firing alerts via the Alertmanager datasource
```

Grafana only *displays* these alerts — the rules are evaluated by vmalert, so
they keep working even if Grafana is down.

### Adding a new alert source

1. Copy `templates/vmrule-daikin.yaml` to `templates/vmrule-<domain>.yaml`.
2. Set a new `component` label (e.g. `solar`, `network`). Routing in
   `values.yaml` groups by `component` and needs no change.
3. Pick `severity`: `critical` (notifies immediately, repeats hourly),
   `warning` (30 s grouping, repeats every 12 h) or `info`.

Alert templates use Go syntax (`{{ $labels.instance }}`) which collides with
Helm's. Wrap those strings in backticks so Helm passes them through:

```yaml
summary: {{ `"Problem on {{ $labels.instance }}"` }}
```

### Home Assistant receiver

Alertmanager POSTs to an HA webhook. The webhook id is the only thing guarding
that endpoint, so the URL lives in the SealedSecret
`templates/sealed-secret-ha-webhook.yaml` and never in plain text here.

Routing in `values.yaml` silences `Watchdog`, `InfoInhibitor`, and bundled
`info`-level alerts (alerts without a `component` label), while preserving
custom `info` alerts such as `HostUpdatesPending` and `StorageRoundtripSkipped`.
Noisy bundled rules (`RecordingRulesNoData`, `CPUThrottlingHigh`,
`UncleanShutdown`, `KubeQuotaAlmostFull`, `KubeQuotaFullyUsed`) are disabled,
and evaluation-error alerts require `15m` persistence and are inhibited while
`ServiceDown` is firing.

HA side — create an automation (`id: cluster_alerts_webhook`) with a `webhook`
trigger using the matching id. It groups each Alertmanager payload into a single
deterministic `persistent_notification` card (`cluster_alert_<component_><alertname>`),
formats titles and Markdown bodies cleanly, cleans up legacy per-fingerprint
notifications, and dismisses the notification once all alerts in the group
resolve:

```yaml
- id: cluster_alerts_webhook
  alias: "Cluster: Alertmanager-Benachrichtigungen"
  triggers:
    - trigger: webhook
      webhook_id: <id from the sealed secret>
      allowed_methods: [POST]
      local_only: true
  actions:
    - variables:
        grouped_id: >-
          {%- set g_alert = trigger.json.groupLabels.alertname | default(trigger.json.commonLabels.alertname | default('unknown')) -%}
          {%- set g_comp = trigger.json.groupLabels.component | default(trigger.json.commonLabels.component | default('')) -%}
          {%- set comp_slug = g_comp | lower | regex_replace('[^a-z0-9_]+', '_') | regex_replace('^_+|_+$', '') -%}
          {%- set alert_slug = g_alert | lower | regex_replace('[^a-z0-9_]+', '_') | regex_replace('^_+|_+$', '') -%}
          cluster_alert_{{ comp_slug ~ '_' if comp_slug else '' }}{{ alert_slug }}
    - if:
        - condition: template
          value_template: "{{ (trigger.json.alerts | default([]) | selectattr('status', 'equalto', 'firing') | list | length) == 0 }}"
      then:
        - action: persistent_notification.dismiss
          data:
            notification_id: "{{ grouped_id }}"
      else:
        - action: persistent_notification.create
          data:
            notification_id: "{{ grouped_id }}"
            title: >-
              ... # severity icon + spaced alertname + optional firing count
            message: >-
              ... # cleaned summary/description Markdown + target list + source metadata
```

The payload is the standard Alertmanager webhook format: `status`
(`firing`/`resolved`), `alerts[]` with `labels` and `annotations`, `groupLabels`,
and `commonLabels`. `send_resolved: true` is set, so recoveries arrive as well.

### Checking alerts

```bash
kubectl port-forward -n default svc/vmalert-vm 8080:8080          # rule status
kubectl port-forward -n default svc/vmalertmanager-vm 9093:9093   # active alerts
```
