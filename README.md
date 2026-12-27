# Streamline Cards
My personal collection of [Streamline Card](https://github.com/brunosabot/streamline-card) templates for Home Assistant Lovelace dashboards.
Each card is defined in its own YAML file under `templates/`. The main `streamline_templates.yaml` simply references them using Streamline's native `!include` support.

## How Templates Work
- `streamline_templates.yaml` maps each template name to its file:
  ```yaml
  homelab_node: !include templates/homelab_node.yaml
  homelab_service: !include templates/homelab_service.yaml
  ```
- Include paths are resolved relative to the main file, so the `templates/` folder must sit next to `streamline_templates.yaml`.
- Variables containing `entity` trigger Home Assistant's entity picker; variables containing `icon` trigger the icon picker.

## Usage / Deployment
1. Copy the whole folder to your Home Assistant configuration directory:
   `/config/www/community/streamline-card/`
   (keep `streamline_templates.yaml` and `templates/` together so `!include` paths resolve).
2. Refresh your browser and clear the cache once so the card re-reads the templates.
3. Reference a template in your dashboard with a `custom:streamline-card` entry.

## Cards
| Card | Purpose |
|---|---|
| [`homelab_node`](#homelab_node) | Display-only node tile with status chip, optional IP subtitle and uptime, and CPU/RAM/disk usage gauges |
| [`homelab_service`](#homelab_service) | Single-line clickable service tile with an Online/Offline/Unknown pill and compact CPU/RAM/disk gauges |
| [`homelab_cluster`](#homelab_cluster) | Single-line clickable cluster banner with online node/VM/LXC count pills |
| [`homelab_services`](#homelab_services) | Single-line display-only services header with online/offline count pills |

The homelab cards are built with `custom:button-card` and `card-mod`. Card height follows the dashboard grid: add `grid_options: {rows: N}` to a `custom:streamline-card` entry for square-ish tiles in a 2×2 layout.

### homelab_node

A display-only tile for a homelab node (e.g. a Proxmox host or VM); tapping it does nothing. The header shows an accent-colored icon, the node name with a status chip (Online/Offline/Unknown; green = `on`, red = `off`, grey = unknown), and an optional muted subtitle such as the node IP. Below is a row of circular CPU, RAM, and disk gauges; each shows a 0–100% ring and percentage. Gauges use the theme's semantic colors: ≤ 70% `--success-color`, ≤ 85% `--warning-color`, > 85% `--error-color`. When the node is not online or a metric is unavailable, the value shows a muted "—" and an empty ring. An optional uptime entity adds a muted footer line (`up <state>`).

**Editable variables:**
| Variable | Description |
|---|---|
| `icon` | Icon shown in the header (mdi icon). |
| `name` | Node name shown in the header. |
| `status_entity` | Binary entity driving the status chip and metric state (e.g. a ping sensor). |
| `cpu_entity` | Sensor entity for the CPU usage gauge (percent). |
| `ram_entity` | Sensor entity for the RAM usage gauge (percent). |
| `disk_entity` | Sensor entity for the disk usage gauge (percent). |
| `accent` | Optional icon color (hex or `primary`); defaults to the theme primary color. |
| `subtitle` | Optional muted line under the name, typically the node IP address. |
| `uptime_entity` | Optional sensor whose state fills the footer line; the footer hides when omitted. |

The old `url` variable was removed: nodes no longer link anywhere. Delete `url` from existing `homelab_node` dashboard entries.

### homelab_service

A single-line, clickable tile for a homelab service (e.g. a web app or container); tapping anywhere on the card opens `url`. One row shows the accent-colored icon, service name, an explicit status pill (green = `on`, red = `off`, grey = unknown), and compact circular CPU, RAM, and disk gauges using the same thresholds as `homelab_node`. When the service is not online or a metric is unavailable, the gauge value shows a muted "—" and an empty ring.

**Editable variables:**
| Variable | Description |
|---|---|
| `icon` | Icon shown in the header (mdi icon). |
| `name` | Service name shown in the header. |
| `url` | URL opened when the card is tapped. |
| `status_entity` | Binary entity that drives the Online/Offline/Unknown pill and metric state. |
| `cpu_entity` | Sensor entity for the CPU usage gauge (percent). |
| `ram_entity` | Sensor entity for the RAM usage gauge (percent). |
| `disk_entity` | Sensor entity for the disk usage gauge (percent). |
| `accent` | Optional icon color (hex or `primary`); defaults to the theme primary color. |

### homelab_cluster

A single-line, banner-like cluster overview tile built to sit alongside `homelab_node` and `homelab_service`; tapping anywhere opens the Proxmox UI. One row shows the accent-colored icon, cluster name, chevron, and right-aligned online count pills for nodes, VMs, and LXCs; each pill is hidden when its count entity is omitted. Resource usage is shown on the individual node cards.

**Editable variables:**
| Variable | Description |
|---|---|
| `icon` | Icon shown in the header (mdi icon). Defaults to `mdi:server-network`. |
| `name` | Cluster name shown in the header. |
| `url` | URL opened when the card is tapped (e.g. the Proxmox UI). |
| `nodes_online_entity` | Optional sensor counting online nodes; its pill hides when omitted. |
| `vms_online_entity` | Optional sensor counting online VMs; its pill hides when omitted. |
| `lxcs_online_entity` | Optional sensor counting online LXCs; its pill hides when omitted. |
| `accent` | Optional icon color (hex or `primary`); defaults to the theme primary color. |

### homelab_services

A single-line, display-only section header built to sit above a stack of `homelab_service` tiles; tapping it does nothing. One row shows the accent-colored icon, the header name, and right-aligned count pills summarising all services: an Online pill (green when the count is above zero, muted otherwise) and an Offline pill derived as `total_entity` minus `online_entity`, shown in red only when services are down. When the online sensor is unavailable the pill shows a muted "—"; the Offline pill hides when `total_entity` is omitted or the difference cannot be derived.

**Editable variables:**
| Variable | Description |
|---|---|
| `name` | Header name shown in the header. Defaults to `Services`. |
| `icon` | Icon shown in the header (mdi icon). Defaults to `mdi:server`. |
| `online_entity` | Sensor counting online services (e.g. a template sensor over the services' status entities). |
| `total_entity` | Optional sensor counting all services; the Offline pill derives from it and hides when omitted. |
| `accent` | Optional icon color (hex or `primary`); defaults to the theme primary color. |