# Core Plugins

M<>M Relay includes several built-in plugins that extend its functionality. These plugins can be enabled in your configuration file.

## Available Core Plugins

| Plugin       | Command         | Matrix Support | Radio Support | Description                                                               |
| ------------ | --------------- | -------------- | ------------- | ------------------------------------------------------------------------- |
| `ping`       | `!ping`         | yes            | yes           | Check connectivity with the relay                                         |
| `health`     | `!health`       | yes            | no            | Show mesh health with clearer status messages                             |
| `weather`    | `!weather`      | no             | yes           | Weather forecasts with current/hourly/weekly modes and location overrides |
| `weather`    | `!hourly`       | no             | yes           | Weather forecasts with current/hourly/weekly modes and location overrides |
| `weather`    | `!weekly`       | no             | yes           | Weather forecasts with current/hourly/weekly modes and location overrides |
| `telemetry`  | `!batteryLevel` | yes            | no            | Graph of avg Mesh battery level for last 12 hours                         |
| `telemetry`  | `!voltage`      | yes            | no            | Graph of avg Mesh battery voltage for last 12 hours                       |
| `telemetry`  | `!airUtilTx`    | yes            | no            | Graph of avg Mesh airUtilTx for last 12 hours                             |
| `mesh_relay` |                 | yes            | yes           | Relays radio packets between a Mesh and a Matrix room                     |
| `map`        | `!map`          | yes            | no            | Map of mesh radio nodes with precision circles and async rendering        |
| `nodes`      | `!nodes`        | yes            | no            | List all nodes in the mesh network                                        |

_Note: The `mesh_relay` plugin is experimental and needs more work before it's fully operational._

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

## Map Plugin

The Map plugin displays mesh radio nodes on a world map with precision circles showing node ranges. Node locations are randomly placed up to 10km away from their actual location to protect privacy. Uses async rendering for improved performance.

### Map Options

- **Default**: `!map` - Shows nodes with zoom level 8 and size 1000x1000px
- **Custom Zoom**: `!map zoom=5` - Zoom level 0-30 (lower = more area, less detail)
- **Custom Size**: `!map size=800,900` - Image dimensions in pixels (max 1000x1000)
- **Combined**: `!map zoom=5 size=800,900` - Multiple options can be combined

### Features

- Precision circles based on firmware-reported precision bits
- Async image generation to prevent blocking
- Automatic centering on average node location
- Labeled markers showing node short names

## Weather Plugin

The Weather plugin provides weather forecasts for mesh radio nodes using their GPS locations. It supports multiple forecast modes and location overrides.

### Weather Commands

- **`!weather`** - Shows current weather conditions with humidity, wind, and precipitation data
- **`!hourly`** - Shows compact hourly forecast (+3h, +6h, +12h from current time)
- **`!weekly`** - Shows 7-day daily weather summary with high/low temperatures

### Location Options

All commands support optional `location=` parameter:

- **Node Location**: Default behavior uses the radio node's GPS coordinates
- **Custom Location**: `!weather location=New York, NY` - Geocodes location name
- **Coordinates**: `!weather location=40.7128,-74.0060` - Use specific latitude/longitude

### Features

- Automatic geocoding for location names using Open-Meteo API
- Fallback to mesh network average location if node GPS unavailable
- Humidity, wind speed/direction, and precipitation data
- Temperature in Celsius (°C) or Fahrenheit (°F) based on units config
- Async processing to prevent blocking

## Creating Your Own Plugins

We encourage users to contribute their own plugins. See the [Plugin Development Guide](Plugin-Development-Guide.md) for details.

For a list of available community plugins, see the [Community Plugin List](Community-Plugin-List.md).
