# Core Plugins

M<>M Relay includes several built-in plugins that extend its functionality. These plugins can be enabled in your configuration file.

## Available Core Plugins

| Plugin      | Command         | Matrix Support | Radio Support | Description                                                                                                     |
| ----------- | --------------- | -------------- | ------------- | --------------------------------------------------------------------------------------------------------------- |
| `help`      | `!help`         | yes            | no            | List all available commands or show help for a specific command                                                 |
| `ping`      | `!ping`         | yes            | yes           | Check connectivity with the relay; explicit `!ping` replies with `pong!`; optional mimic mode remains mesh-side |
| `health`    | `!health`       | yes            | no            | Show mesh health with clearer status messages                                                                   |
| `weather`   | `!weather`      | no             | yes           | Weather forecasts with current/hourly/daily modes and location overrides                                        |
| `weather`   | `!hourly`       | no             | yes           | Weather forecasts with current/hourly/daily modes and location overrides                                        |
| `weather`   | `!daily`        | no             | yes           | Weather forecasts with current/hourly/daily modes and location overrides                                        |
| `telemetry` | `!batteryLevel` | yes            | no            | Graph of avg Mesh battery level for last 12 hours                                                               |
| `telemetry` | `!voltage`      | yes            | no            | Graph of avg Mesh battery voltage for last 12 hours                                                             |
| `telemetry` | `!airUtilTx`    | yes            | no            | Graph of avg Mesh airUtilTx for last 12 hours                                                                   |
| `map`       | `!map`          | yes            | no            | Map of mesh radio nodes with precision circles and async rendering                                              |
| `nodes`     | `!nodes`        | yes            | no            | List all nodes in the mesh network                                                                              |
| `drop`      | `!drop`         | no             | yes           | Location-based message delivery; stores messages at a position and delivers them to nearby nodes                |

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

Call a plugin by sending its command to the M<>M Relay bot in your Matrix room. Core plugins require @ mentions by default.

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

## Map Plugin

The Map plugin displays mesh radio nodes on a world map with precision circles showing node ranges. Node locations are randomly placed up to 10km away from their actual location to protect privacy. Uses async rendering for improved performance.

### Map Options

- **Default**: `!map` - Shows nodes with zoom level 8 and size 1000x1000px
- **Custom Zoom**: `!map zoom=5` - Zoom level 0-30 (lower = more area, less detail)
- **Custom Size**: `!map size=800,900` - Image dimensions in pixels (max 1000x1000)
- **Combined**: `!map zoom=5 size=800,900` - Multiple options can be combined

### Map Features

- Precision circles based on firmware-reported precision bits
- Async image generation to prevent blocking
- Automatic centering on average node location
- Labeled markers showing node short names

## Weather Plugin

The Weather plugin provides weather forecasts for mesh radio nodes using their GPS locations. It supports multiple forecast modes and location overrides.

### Weather Commands

- **`!weather`** - Shows current weather conditions with humidity, wind, and precipitation data
- **`!hourly`** - Shows compact hourly forecast (+3h, +6h, +12h from current time)
- **`!daily`** - Shows 7-day daily weather summary with high/low temperatures

### Location Options

All commands support optional `location=` parameter:

- **Node Location**: Uses the radio node’s GPS coordinates
- **Custom Location**: `!weather location=New York, NY`
- **Coordinates**: `!weather location=40.7128,-74.0060`

### Weather Features

- Automatic geocoding via Open-Meteo API
- Fallback to mesh average location if GPS is unavailable
- Humidity, wind, and precipitation data
- Temperature units based on config (°C / °F)
- Async processing

## Creating Your Own Plugins

We encourage users to contribute their own plugins. See the [Plugin Development Guide](Plugin-Development-Guide.md) for details.

For a list of available community plugins, see the [Community Plugin List](Community-Plugin-List.md).
