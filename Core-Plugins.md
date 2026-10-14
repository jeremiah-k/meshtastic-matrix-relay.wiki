# Core Plugins

Core plugins ship with MMRelay. Enable the ones you need under `plugins` in your configuration; custom and community plugins use separate sections. See the [Plugin Development Guide](Plugin-Development-Guide) for installation and authoring.

## Available plugins

| Plugin         | Matrix commands                           | Mesh commands                    | Purpose                                                                                                             |
| -------------- | ----------------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| help           | `!help`, `!help <command>`                | None                             | List commands from active plugins and show their descriptions.                                                      |
| ping           | `!ping`                                   | `!ping`                          | Check that the relay can receive and respond to a message.                                                          |
| health         | `!health`                                 | None                             | Summarize cached node count, battery, transmit air utilization, and SNR.                                            |
| weather        | `!weather`, `!hourly`, `!daily`           | Same commands                    | Get conditions or forecasts using a location override or cached positions.                                          |
| telemetry      | `!batteryLevel`, `!voltage`, `!airUtilTx` | None; records incoming telemetry | Graph hourly telemetry averages over the last 12 hours.                                                             |
| map            | `!map`                                    | None                             | Render cached positions and reported precision circles.                                                             |
| nodes          | `!nodes`                                  | None                             | Display cached node information with [filters, sorting, limits, and field selection](Nodes-Plugin#listing-queries). |
| mesh_beacon    | `!beacons`, `!mesh_beacon`                | Receives native beacon packets   | Save mesh invitations and produce share URLs or QR codes.                                                           |
| drop           | None                                      | `!drop <message>`                | Store a message at the sender's cached location for nearby-node pickup.                                             |
| mesh_relay     | None                                      | None                             | Relay packet envelopes between mapped rooms and radios, separate from ordinary text bridging.                       |
| debug          | None                                      | None                             | Log incoming packets at debug level without consuming them.                                                         |
| meshtastic_cli | `!meshtastic` in its designated room      | None                             | Run authorized remote-node administration commands.                                                                 |

Plugins that use firmware-specific features check the connected radio and installed client capabilities. See each guide for requirements and configuration.

## Configuration and command addressing

On Linux and macOS, the default configuration file is `~/.mmrelay/config.yaml`; MMRELAY_HOME can select another runtime home. Windows uses its application-data location by default. Add entries to the existing `plugins` mapping:

1. Run `mmrelay paths` with the same home overrides as your running relay, then edit its configuration. Windows users can open it with **MM Relay Config** or `mmrelay config edit`.
2. Enable a small set of plugins using the example below. Merge entries into the existing `plugins` mapping rather than adding a second top-level key.
3. Restart the relay and check that the `Plugins: Loaded:` log includes those names.
4. In a mapped Matrix room, mention the bot and send `!ping`; expect `pong!`. Then try `!help` to see commands from the plugins that actually loaded.

```yaml
plugins:
  require_bot_mention: true
  ping:
    active: true
  nodes:
    active: true
  weather:
    active: true
    require_bot_mention: false
```

Core Matrix commands require a bot mention by default. Mention the bot in your Matrix client and send `!nodes`. The global plugins.require_bot_mention setting and a plugin's own setting can override this requirement. Custom and community plugins default to not requiring a mention unless configuration overrides that default. Meshtastic CLI has its own dedicated-room default.

For the example above, mentioning the bot is required for `!ping` and `!nodes`, but a bare `!weather` is accepted because that plugin overrides the setting. Select the bot's mention in your Matrix client; typing another account's name is not a mention of the relay. If a command is silent, check membership, the room mapping, startup errors, and mention settings before enabling more plugins.

Examples below omit the mention for readability. Matrix commands normally operate in mapped rooms; channels controls mesh-side responses for plugins that use the channel helper, not Matrix command permissions.

Many command plugins add ✅ or ❌ reactions. Reactions are not a universal plugin requirement and do not prove delivery to a remote radio. A mesh send can be accepted by the queue before transmission.

## Ping

`!ping` replies with `pong!` in the default mode. Mesh replies include a reply reference to the original packet. The plugin checks enabled channels and can respond to DMs addressed to the relay.

```yaml
plugins:
  ping:
    active: true
    mimic_mode: false
    display_hops: false
    # channels: []  # Respond only to DMs on the mesh.
```

Enable mimic_mode to recognize full mesh messages such as `ping`, `Ping?`, and `!!!ping!!!`, mirroring their case and punctuation. It does not change Matrix matching. Messages such as `ping now` do not match. Up to five `!` or `?` wrapper characters on either side are mirrored; longer wrappers produce `Pong...`.

With `mimic_mode: true`, for example:

| Mesh message | Reply |
| --- | --- |
| `ping` | `pong` |
| `!PING` | `!PONG` |
| `Ping?` | `Pong?` |
| `!!!ping!!!` | `!!!pong!!!` |
| `ping now` | No ping reply. |

Use explicit `!ping` when mimic mode is disabled. `require_bot_mention` changes Matrix addressing; it does not enable or disable mesh mimic matching.

Enable display_hops to append a hop count to responses to packets with usable LoRa hop information. Direct and MQTT messages do not receive that suffix.

## Help

- `!help` lists command names from active plugins.
- `!help weather` shows the weather plugin's description. Supply the name without a leading `!`.

Plugins with no Matrix commands do not add entries. Help descriptions are plugin-provided; use the detailed guides for configuration and syntax.

## Health

`!health` summarizes the connected client's cached node database:

- Total node count.
- Average and median battery percentage.
- Count of nodes at or below 10% battery.
- Average and median transmit air utilization (airUtilTx).
- Average and median SNR.

These are reported metrics, not a live poll of every node or a connectivity guarantee. Health uses reported battery values; the nodes plugin's "Powered" display convention does not change this calculation.

## Weather

All three commands work on Matrix and the mesh:

| Command    | Forecast                                                                |
| ---------- | ----------------------------------------------------------------------- |
| `!weather` | Current weather, including available humidity, wind, and precipitation. |
| `!hourly`  | Compact forecast for +3, +6, and +12 hours.                             |
| `!daily`   | Seven-day summary with daily highs and lows.                            |

Supply a place name or coordinates directly after the command:

```text
!weather New York
!hourly 40.7128,-74.0060
!daily 40.7128 -74.0060
```

There is no location= argument. On the mesh, an omitted override uses the sender's cached position when available, then falls back to the average of valid mesh positions. On Matrix, an omitted override uses the mesh average. Place names are geocoded through Open-Meteo.

Marine forecasts are requested when coordinates are available. On the mesh, terrestrial and marine data are combined when they fit within 200 UTF-8 bytes; otherwise they are sent separately. Matrix replies can include both without that mesh payload limit.

```yaml
plugins:
  weather:
    active: true
    units: metric
    command_aliases:
      wx: weather
      meteo: daily
```

metric is the default: °C, km/h, and meters. imperial uses °F, mph, and feet. These aliases enable `!wx` and `!meteo` on both interfaces.

## Telemetry

`!batteryLevel`, `!voltage`, and `!airUtilTx` generate image graphs of hourly averages over the last 12 hours. Without arguments, they use stored records across nodes. To select one node, use the Meshtastic ID under which its telemetry was recorded:

```text
!batteryLevel !a4bf9d0c
```

The argument is a node ID, not a short-name lookup. The plugin records telemetry received while active; it does not fetch historical data on demand. Record limits can make the available history shorter than the graph's 12-hour window.

Start with `!batteryLevel` for the stored network-wide data, then use `!batteryLevel !a4bf9d0c` to select one node. If a graph is empty, allow the active plugin to receive telemetry and check the node's reported ID; restarting it cannot recover records that were never received.

```yaml
plugins:
  telemetry:
    active: true
```

The implementation retains 50 records per node; older records are discarded when that limit is exceeded. This is a plugin class limit, not a max_data_rows_per_node configuration override.

## Map

`!map` renders cached positions with short-name labels. Circles show approximate uncertainty derived from firmware-reported precision bits; they do not show radio coverage or range.

The plugin uses cached coordinates directly. It does not randomly move nodes or add a privacy offset. Choose the precision shared by your nodes and the room audience accordingly.

```text
!map
!map zoom=5
!map size=800,900
!map zoom=5 size=800,900
```

Default zoom is 12 and default size is 1000 × 1000 pixels. Zoom accepts 0–30; dimensions are clamped to 1–1000 pixels. Configuration can set zoom, image_width, and image_height. The map centers on the average position and renders outside the event loop.

To change the defaults rather than specifying options on each command:

```yaml
plugins:
  map:
    active: true
    zoom: 10
    image_width: 800
    image_height: 900
```

Restart after changing configuration. If no map is available, check whether the connected client's node cache contains usable positions; the command does not request a new GPS fix from every node.

## Nodes

`!nodes` displays cached names, hardware, power, SNR, hops, relative last-seen time, and any received status message. Configure selected fields with plugins.nodes.fields.

See [Nodes Plugin](Nodes-Plugin) for aliases, custom paths, credential screening, limits, sorting, filters, and per-listing fields.

For a first query, try `!nodes limit 10`, then `!nodes sort snr desc limit 5` to inspect the strongest cached SNR readings. Use `!nodes help` for syntax. The linked guide contains the copyable field configuration and the complete filter examples.

## Mesh Beacon

mesh_beacon enables firmware listening and saves received invitations. Use `!beacons` to list invitations visible in the room and request details, share URLs, or QR codes.

See [Mesh Beacon Plugin](Mesh-Beacon-Plugin) for requirements, routing, moderator controls, and the distinction between receiving an offer and applying it. The plugin preserves broadcast settings; it does not configure broadcasts or automatically join an advertised mesh.

## Drop

`!drop <message>` stores text at the sender's cached GPS position. As further packets arrive, the plugin checks the originating node's cached position and queues nearby drops as DMs. The original dropper cannot collect their own message.

```yaml
plugins:
  drop:
    active: true
    radius_km: 5
```

The default radius is 5 km. Pickup is packet-driven, not continuous tracking. A collected drop is removed from the store rather than delivered to every passing node. Missing positions prevent storage or pickup; queueing a DM does not confirm receipt.

Drop has no Matrix command interface. The BasePlugin channel helper does not automatically restrict every plugin; Drop's handler does not apply it.

## Packet relay and debugging

mesh_relay carries serialized radio packets in Matrix event metadata for another compatible relay to process. It has no user commands and is separate from the normal text bridge. Enable it only when packet forwarding is intended; it can carry non-text application traffic.

debug logs incoming Meshtastic packets at debug level and returns control to other plugins. Enabling it does not change the logging level or provide a command. Packet logs can contain message and node information.

## Meshtastic CLI

meshtastic_cli runs authorized mtjk commands against known remote nodes from a designated Matrix room. It is disabled by default.

See [Meshtastic CLI Plugin](Meshtastic-CLI-Plugin) for setup, power levels, command boundaries, timeouts, and the distinction between successful dispatch and a verified device result.
