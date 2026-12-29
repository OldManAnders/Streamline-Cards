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
| [`homelab_cluster`](#homelab_cluster) | Clickable cluster banner with online node/VM/LXC count pills and an optional power consumption pill; pills wrap below the name when space is tight |
| [`homelab_services`](#homelab_services) | Single-line display-only services header with online/offline count pills |

The homelab cards are built with `custom:button-card` and `card-mod`. Card height follows the dashboard grid: add `grid_options: {rows: N}` to a `custom:streamline-card` entry for square-ish tiles in a 2×2 layout.

### homelab_node

A display-only tile for a homelab node (e.g. a Proxmox host or VM); tapping it does nothing. The header spans the full card width and shows the node name with a status chip (Online/Offline/Unknown; green = `on`, red = `off`, grey = unknown), and an optional muted subtitle such as the node IP. Below is a row of circular CPU, RAM, and disk gauges; each shows a 0–100% ring and percentage. Gauges use the theme's semantic colors: ≤ 70% `--success-color`, ≤ 85% `--warning-color`, > 85% `--error-color`. When the node is not online or a metric is unavailable, the value shows a muted "—" and an empty ring. An optional uptime entity adds a muted footer line (`up <state>`).

**Editable variables:**
| Variable | Description |
|---|---|
| `name` | Node name shown in the header. |
| `status_entity` | Binary entity driving the status chip and metric state (e.g. a ping sensor). |
| `cpu_entity` | Sensor entity for the CPU usage gauge (percent). |
| `ram_entity` | Sensor entity for the RAM usage gauge (percent). |
| `disk_entity` | Sensor entity for the disk usage gauge (percent). |
| `subtitle` | Optional muted line under the name, typically the node IP address. |
| `uptime_entity` | Optional sensor whose state fills the footer line; the footer hides when omitted. |

The old `url`, `icon`, and `accent` variables were removed: nodes no longer link anywhere and show no icon. Delete `url`, `icon`, and `accent` from existing `homelab_node` dashboard entries.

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

A banner-like cluster overview tile built to sit alongside `homelab_node` and `homelab_service`; tapping anywhere opens the Proxmox UI. The header shows a small accent-colored icon, the cluster name immediately followed by a chevron, and right-aligned pills for online nodes, VMs, and LXCs plus power consumption; each pill is hidden when its entity is omitted, so the Nodes pill can be replaced by setting `power_entity` and omitting `nodes_online_entity`. On narrow cards (such as mobile view) the pills wrap below the name, and wrap among themselves if still too wide. The power pill shows the sensor value (trimmed to 2 decimals) with its `unit_of_measurement`, e.g. `Power 342.6 W`, in the accent color. Resource usage is shown on the individual node cards.

**Editable variables:**
| Variable | Description |
|---|---|
| `name` | Cluster name shown in the header. |
| `icon` | Small icon shown next to the name (mdi icon). Defaults to `mdi:server-network`. |
| `url` | URL opened when the card is tapped (e.g. the Proxmox UI). |
| `nodes_online_entity` | Optional sensor counting online nodes; its pill hides when omitted. |
| `vms_online_entity` | Optional sensor counting online VMs; its pill hides when omitted. |
| `lxcs_online_entity` | Optional sensor counting online LXCs; its pill hides when omitted. |
| `power_entity` | Optional power consumption sensor; pill hides when omitted. Value shown to 2 decimals with its unit (e.g. `342.6 W`). |
| `accent` | Optional icon and power pill color (hex or `primary`); defaults to the theme primary color. |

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

### climate_tile

A small square tile for one climate entity (e.g. a thermostat or thermostatic radiator valve for a room), built to sit in a 2-column grid (`grid_options: {rows: N}` on the `custom:streamline-card` entry sizes it square-ish). The centre shows a big accent-colored zone icon (e.g. `mdi:sofa` for a living room), muted when the zone is off, idle, or unavailable. The top-right badge shows the HVAC state — the entity's `hvac_action` when available (Heating, Cooling, Drying, Fan, Idle), otherwise its mode — colour-coded by kind; a missing/unavailable entity shows a muted "Unavailable" badge. The top-left badge shows the battery only when low: a percentage with a level icon for a numeric sensor (warning at or below `battery_low`, error at or below 10%), or "Battery low" for a binary sensor that is on. Under the icon are the zone name and the current/target temperatures (`21.5° → 22°`, or an em dash when unavailable). Tapping opens Home Assistant more-info; the tile exposes no setpoint controls.

**Editable variables:**
| Variable | Description |
|---|---|
| `climate_entity` | The `climate.*` entity shown by the tile. |
| `icon` | Big zone icon shown in the centre (mdi icon). |
| `name` | Optional zone label under the icon; defaults to the entity's friendly name. |
| `battery_entity` | Optional sensor reporting battery percent, or a binary sensor that is on when low; the badge hides when unset or not low. |
| `battery_low` | Optional percent at or below which a numeric battery sensor counts as low. Defaults to `20`. |
| `accent` | Optional icon color (hex or `primary`) while the zone is actively heating, cooling, drying, or fanning; defaults to the theme primary color. |