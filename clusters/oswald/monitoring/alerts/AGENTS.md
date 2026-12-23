# Alerting rules guide

This directory contains the `PrometheusRule` definitions for the `oswald` cluster. All alert rules follow the format below so notifications stay short, consistent, and useful.

## Required alert format

Every alert must have:

- `labels.severity`: `critical` or `warning`.
- At least one meaningful identity label from the metrics, such as:
  - `node` (preferred; add via scrape relabeling if needed)
  - `instance` (secondary/debug context)
  - `namespace`, `pod`, `daemonset`
  - `volume`, `pvc`, `pvc_namespace`, `disk`, `backup`
  - `pool`, `vdev`, `dataset`, `service`
  - `name`, `device`, `device_name`, `port_id`, `site_name`
- `annotations.summary`: short headline with condition + target.
- `annotations.description`: one concise sentence with the measured value/state, threshold/expected state, and duration.

Do not omit `summary` or `description`. Do not use raw IP addresses as the primary identity when a node/device name is available.

## Annotation style

### `summary`

Pattern: **condition + target**, no trailing period, aim for roughly <= 80 characters.

Examples:

- `High CPU temperature on oswald-talos-1`
- `Proxmox guest plex on oswald-pve-0 is down`
- `Longhorn volume prometheus-... on oswald-talos-2 is degraded`
- `TrueNAS pool pool-1 is unhealthy`
- `UniFi port speed degraded on USW Pro Max 24 PoE Port 1`

### `description`

Pattern: **value/state + threshold/expected state + duration**. Keep it to one short paragraph; add an action hint only when it is genuinely useful.

Examples:

- `CPU package temperature on oswald-talos-1 (192.168.4.208:9100) is 82.9°C (threshold: 80°C for 5m).`
- `Memory usage on Proxmox VM 'plex' (ID: qemu/101) is 96.4% (threshold: 95% for 10m).`
- `Cilium is denying 12.4 packets/s on oswald-talos-1 (threshold: 5/s for 5m).`
- `Disk sda on oswald-pve-0 is at 56.2°C (threshold: 55°C for 5m).`

Rules for wording and values:

- Use `threshold: <value> for <duration>` so the threshold and `for:` match the expression.
- Match the `for:` value and any `offset`/window in the expression.
- Use humanized values: `humanize`, `humanizePercentage`, `humanizeDuration`, or `printf "%.1f"` where appropriate.
- Use `°C` for temperatures and `%` for percentages.
- Do not rely on the notification automation adding label lines; `summary` and `description` must stand alone.
- Keep the same identity in `summary` and the expression labels; do not reference a label that the PromQL aggregation has dropped.

## Expression and label rules

- Keep identity labels through aggregations. Never use `count(...)` or `sum(...)` without `by (...)` if the resulting alert references labels in its annotations.
- Prefer per-entity alerts over aggregate alerts when the entity (node, volume, pool, device) is actionable. Multiple alerts are grouped by Alertmanager and rendered into one notification.
- Use `max by (...)` / `sum by (...)` to remove scrape metadata (`pod`, `namespace`, `container`, etc.) from infrastructure alerts when it is noisy, but keep the identity labels listed in the summary/description.
- Do not put Go/Prometheus templates (`{{ ... }}`) in `labels`; templates are only expanded in `annotations`.
- Do not add an `issue` label; it duplicates annotations and cannot be templated.
- `node-exporter` metrics receive their `node` label through the `prometheus-node-exporter` ServiceMonitor relabeling in `clusters/oswald/monitoring/kube-prom-stack/release.yaml`. Use `{{ $labels.node }}` in node-exporter alerts.
- Static scrape targets can carry a `device` label (for example `Home Assistant Yellow` and `TrueNAS`) so single-instance services get friendly names.

## Notification contract

The Home Assistant webhook automation (`has-alertmanager-notifications-automation.yaml`) renders:

1. Status + severity + alert name
2. `annotations.summary`
3. `annotations.description`

for both firing and resolved alerts. Keep both annotations populated and concise; no separate label dump is expected in the notification.

## Checklist for new or changed alerts

- [ ] `severity` is set to `critical` or `warning`.
- [ ] `summary` identifies the condition and target without an IP-only name.
- [ ] `description` includes current value/state, threshold/expected state, and duration.
- [ ] Threshold text matches the PromQL expression and `for:` duration.
- [ ] Labels used in annotations survive the PromQL aggregation.
- [ ] No templated labels; no `issue` label.
- [ ] YAML parses cleanly and rules pass `promtool check rules` when available.
- [ ] Sample firing, grouped, and resolved notifications render cleanly in the Home Assistant template.
