# Core Plugins

MMRelay includes several built-in plugins that extend its functionality. These plugins can be enabled in your configuration file.

## Matrix Reactions

All core plugins that handle Matrix commands send emoji reactions as feedback:

- ✅ (check mark) on success
- ❌ (cross mark) on error

This provides immediate visual confirmation that the bot received and processed the command.

## Available Core Plugins

| Plugin      | Command         | Matrix Support | Radio Support | Description                                                                                                     |
| ----------- | --------------- | -------------- | ------------- | --------------------------------------------------------------------------------------------------------------- |
| `help`      | `!help`         | yes            | no            | List all available commands; `!help <command>` shows description for a specific command                         |
| `ping`      | `!ping`         | yes            | yes           | Check connectivity with the relay; explicit `!ping` replies with `pong!`; optional mimic mode remains mesh-side |
| `health`    | `!health`       | yes            | no            | Show mesh health summary: node count, battery, air utilization, SNR, and low-battery node count                 |
| `weather`   | `!weather`      | yes            | yes           | Current weather conditions with humidity, wind, precipitation, and optional marine forecasts                    |
| `weather`   | `!hourly`       | yes            | yes           | Compact hourly forecast (+3h, +6h, +12h) with optional marine data                                              |
| `weather`   | `!daily`        | yes            | yes           | 7-day daily weather summary with high/low temperatures and optional marine data                                 |
| `telemetry` | `!batteryLevel` | yes            | no            | Graph of mesh battery level over the last 12 hours; accepts optional node argument (e.g. `!batteryLevel !ABC`)  |
| `telemetry` | `!voltage`      | yes            | no            | Graph of mesh battery voltage over the last 12 hours; accepts optional node argument                            |
| `telemetry` | `!airUtilTx`    | yes            | no            | Graph of mesh air utilization over the last 12 hours; accepts optional node argument                            |
| `map`       | `!map`          | yes            | no            | Map of mesh radio nodes with precision circles and async rendering                                              |
| `nodes`     | `!nodes`        | yes            | no            | List all nodes with short/long name, hardware model, battery, voltage, SNR, hops, and last seen time            |
| `drop`      | `!drop`         | no             | yes           | Location-based message delivery; stores messages at a position and delivers them to nearby nodes as DMs         |
| `mesh_beacon` | `!beacons`, `!mesh_beacon` | yes | native packets | Enable firmware listening and save received invitations; see [Mesh Beacon Plugin](Mesh-Beacon-Plugin) |

The mesh_beacon plugin preserves broadcast settings while enabling listening and capturing invitations. See [Mesh Beacon Plugin](Mesh-Beacon-Plugin) for room routing, saved invitation commands, share URLs, and QR codes.

## Plugin Locations

Plugins are stored in standardized locations:

- **Core Plugins**: Included in the package
- **Custom Plugins**: `~/.mmrelay/plugins/custom/`
- **Community Plugins**: `~/.mmrelay/plugins/community/`

## Enabling Plugins

To use a plugin, add it to the `plugins` section of your configuration file (`~/.mmrelay/config.yaml`) and set `active: true`:

```yaml
plugins:
  ping:
    active: true
  map:
    active: true
  weather:
    active: true
```

When plugins are activated, they appear in the startup logs:

```text
INFO: Plugins loaded: map, ping, weather
```

## Bot Command Requirements

Core plugins require explicit @ mentions of the bot by default to prevent conflicts in busy Matrix rooms. This behavior can be configured globally or per-plugin.

### Default Behavior

- **Core plugins**: Require @ mentions (e.g., `@bot:matrix.org !map`)
- **Custom plugins**: Do not require mentions by default

### Configuration Options

#### Global Configuration

Set `require_bot_mention` in the plugins section to control all core plugins:

```yaml
plugins:
  require_bot_mention: true # Default: true for core plugins
  ping:
    active: true
  map:
    active: true
```

#### Per-Plugin Overrides

Override the global setting for individual plugins:

```yaml
plugins:
  require_bot_mention: true
  ping:
    active: true
    require_bot_mention: false # Override: allow bare commands
  map:
    active: true # Uses global setting (true)
```

### Examples

With `require_bot_mention: true` (default):

- ✅ `@bot:matrix.org !map` - Works
- ❌ `!map` - Ignored

With `require_bot_mention: false`:

- ✅ `@bot:matrix.org !map` - Works
- ✅ `!map` - Works

## Using Plugin Commands

Call a plugin by sending its command to the MMRelay bot in your Matrix room. Core plugins require @ mentions by default.

For example, to use the map plugin, send:

```text
@bot:matrix.org !map
```

Or configure `require_bot_mention: false` to allow bare commands like `!map`.

## Ping Plugin

The Ping plugin provides a simple connectivity check on both Matrix and Meshtastic.

### Standard Command Behavior

The expected command is:

- **`!ping`** → replies with `pong!` (default mode)

This explicit response is normalized across Matrix and Meshtastic in default mode; mimic mode remains mesh-side only and uses mimic formatting rules.

On Matrix, responses use ✅/❌ reactions for feedback. On the mesh, responses use `reply_id` for threading (linking the reply to the original ping packet).

### Mimic Mode

The plugin includes an optional mode that allows it to respond to bare ping-style mesh messages without requiring the `!` prefix. Matching must cover the full message (after trimming), not just the first word.

Examples:

- `ping` → `pong`
- `!ping` → `!pong`
- `Ping` → `Pong`
- `PING` → `PONG`
- `!PING` → `!PONG`
- `Ping?` → `Pong?`
- `PiNg!?!` → `PoNg!?!`
- `PING!!!!?` → `PONG!!!!?`
- `!!!ping!!!` → `!!!pong!!!`
- `!!PInG?!!` → `!!POnG?!!`
- `?!?Ping??` → `?!?Pong??`
- `!!!!!Ping?????` → `!!!!!Pong?????`

Ignored examples:

- `ping now` → ignored
- `ping me` → ignored
- `how far does the ping go?` → ignored (not a bare ping-style message)

Leading/trailing `!` and `?` wrappers are supported. Up to 5 wrapper characters on each side are mirrored. If either side exceeds 5, the response falls back to:

- `Pong...`

Fallback examples:

- `!!!!!!Ping????` → `Pong...`
- `??pIng!!!!!!` → `Pong...`

### `mimic_mode` Configuration

Because this behavior is optional and can generate extra mesh replies, it is disabled by default.

```yaml
plugins:
  ping:
    active: true
    mimic_mode: false # Recommended default
```

Enable it if you want the original "playful" behavior:

```yaml
plugins:
  ping:
    active: true
    mimic_mode: true
```

### Important Behavior Notes

- `mimic_mode` only affects mesh-side matching of ping-style messages (with optional `!`/`?` wrappers).
- When disabled, the plugin behaves like other commands and requires `!ping`.
- `require_bot_mention` and `mimic_mode` control different things:
  - `require_bot_mention` → Matrix mention requirement
  - `mimic_mode` → mesh auto-response behavior

## Help Plugin

The Help plugin dynamically discovers and lists commands from all loaded plugins.

- **`!help`** — lists all available commands from all loaded plugins
- **`!help <command>`** — shows the description for a specific command (e.g. `!help !weather`)
- Matrix only (no radio support)

## Health Plugin

The Health plugin provides a mesh health summary. Matrix only (no radio support).

- **`!health`** — shows a mesh health summary

Displayed metrics:

- Total node count
- Battery: average / median percentage
- Nodes with low battery (≤10%)
- Air utilization: average / median
- SNR: average / median

## Weather Plugin

The Weather plugin provides weather forecasts for mesh radio nodes using their GPS locations. It supports multiple forecast modes, location overrides, marine forecasts, and configurable units.

### Weather Commands

- **`!weather`** - Shows current weather conditions with humidity, wind, and precipitation data
- **`!hourly`** - Shows compact hourly forecast (+3h, +6h, +12h from current time)
- **`!daily`** - Shows 7-day daily weather summary with high/low temperatures

All three commands work on both Matrix and radio.

### Location Options

All commands support an optional `location=` parameter:

- **Node Location**: Uses the radio node's GPS coordinates
- **Custom Location**: `!weather location=New York, NY`
- **Coordinates**: `!weather location=40.7128,-74.0060`

### Marine Weather

Weather now includes marine forecasts for locations near water:

- Fetches wave height, wave period, and wave direction from the Open-Meteo marine API
- Automatically combined with terrestrial weather when space allows (≤200 bytes UTF-8)
- When the combined message exceeds the limit, marine data is sent as a separate message
- Marine data respects the `units` setting (wave heights in meters or feet)

### Units Configuration

Controls temperature, wind speed, and wave height units:

```yaml
plugins:
  weather:
    active: true
    units: metric # "metric" (default) or "imperial"
```

- **`metric`** — temperatures in °C, wind speed in km/h, wave heights in meters
- **`imperial`** — temperatures in °F, wind speed in mph, wave heights in feet

### Command Aliases

Custom aliases can be mapped to weather commands:

```yaml
plugins:
  weather:
    active: true
    command_aliases:
      meteo: daily
      wx: weather
```

This allows commands like `!meteo` (resolves to `!daily`) and `!wx` (resolves to `!weather`).

### Weather Features

- Automatic geocoding via Open-Meteo API
- Fallback to mesh average location if GPS is unavailable
- Humidity, wind, and precipitation data
- Marine forecasts (wave height, period, direction) when near water
- Configurable units (metric/imperial)
- Custom command aliases
- Async processing

## Telemetry Plugin

The Telemetry plugin graphs mesh telemetry data over the last 12 hours. Matrix only (no radio support).

Telemetry commands:

- **`!batteryLevel`** — graph of mesh battery level over the last 12 hours
- **`!voltage`** — graph of mesh battery voltage over the last 12 hours
- **`!airUtilTx`** — graph of mesh air utilization over the last 12 hours

All commands accept an optional node argument to graph a specific node:

- **Network-wide**: `!batteryLevel` — shows hourly averages across all nodes
- **Specific node**: `!batteryLevel !ABC` — shows data for the node with short name `ABC`

Telemetry configuration:

```yaml
plugins:
  telemetry:
    active: true
    max_data_rows_per_node: 50 # Max stored data points per node (default: 50)
```

- **`max_data_rows_per_node`** — limits the number of telemetry data points stored per node. Older entries are trimmed when the limit is reached.
- Graphs rendered as images
- 12-hour rolling window

## Map Plugin

The Map plugin displays mesh radio nodes on a world map with precision circles showing node ranges. Node locations are randomly placed up to 10km away from their actual location to protect privacy. Uses async rendering for improved performance.

### Map Options

- **Default**: `!map` - Shows nodes with zoom level 12 and size 1000x1000px
- **Custom Zoom**: `!map zoom=5` - Zoom level 0-30 (lower = more area, less detail)
- **Custom Size**: `!map size=800,900` - Image dimensions in pixels (max 1000x1000)
- **Combined**: `!map zoom=5 size=800,900` - Multiple options can be combined

### Map Features

- Precision circles based on firmware-reported precision bits
- Async image generation to prevent blocking
- Automatic centering on average node location
- Labeled markers showing node short names

## Nodes Plugin

The Nodes plugin lists all nodes in the mesh network with detailed information. Matrix only (no radio support).

- **`!nodes`** — lists all known mesh nodes

Each node entry shows:

- Short name and long name
- Hardware model / device model
- Battery percentage and voltage
- SNR (signal-to-noise ratio in dB)
- Hop distance (direct, N hops away)
- Last seen time (relative)
- Cached node status message, when received from supported firmware

Nodes appear in order of their last-heard time, newest first. Unknown or invalid
timestamps appear last. Older firmware works with the same compact output and
simply omits unreported status messages.

Choose the fields and their order with `plugins.nodes.fields`:

```yaml
plugins:
  nodes:
    active: true
    fields: ["name", "hardware", "power", "snr", "hops", "last_seen", "status"]
```

That example is the default. Other aliases include `short_name`, `long_name`,
`node_id`, `node_num`, `role`, `public_key`, `battery`, `voltage`,
`channel_utilization`, `air_util_tx`, `uptime`, `channel`, `favorite`, `latitude`,
`longitude`, and `altitude`. Public keys are displayed as Base64 when cached as
bytes.

For additional cached data, select a leaf path such as
`environmentMetrics.temperature` or `hostMetrics.freeMemory`. Available data
depends on what the node has reported. Missing optional fields are omitted; a
node with none of its selected fields has a `No fields available` entry.
Malformed or empty field lists fall back to the defaults. Private keys, PSKs,
passwords, administrative session passkeys, and other recognized secret-bearing
paths are withheld even when configured. Whole containers are never displayed.

The plugin displays a connection error if the Meshtastic device is unreachable.

## Drop Plugin

The Drop plugin provides location-based message delivery. Radio only (no Matrix commands).

- **`!drop <message>`** — stores a message at the sender's current GPS position

1. A node sends `!drop <message>` — the message is stored at that node's current GPS position
2. When other nodes pass within the configured radius, they automatically receive the dropped message as a direct message (DM)

Drop configuration:

```yaml
plugins:
  drop:
    active: true
    radius_km: 5 # Delivery radius in kilometers (default: 5)
```

- **`radius_km`** — float, default 5. Controls how close a node must be to the drop location to receive the message.
- Messages are delivered as DMs to nearby nodes
- Requires GPS position from the sending node

## Creating Your Own Plugins

We encourage users to contribute their own plugins. See the [Plugin Development Guide](Plugin-Development-Guide.md) for details.

For a list of available community plugins, see the [Community Plugin List](Community-Plugin-List.md).
