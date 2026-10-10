The nodes core plugin displays the connected Meshtastic client's cached node database in Matrix. It does not poll every node when a listing is requested, and it has no mesh-side command.

Choose the displayed fields in configuration, then use command arguments to filter, sort, limit, or change the fields for an individual reply.

## Enable and choose fields

Core Matrix commands require a mention by default. Mention the bot and send `!nodes`, or configure require_bot_mention for the plugin.

```yaml
plugins:
  nodes:
    active: true
    fields: [name, hardware, power, snr, hops, last_seen, status]
```

This is the default field order. Nodes appear newest first by cached last-heard time, with invalid or missing timestamps last. Missing optional fields are omitted; a node with none of its selected fields gets a "No fields available" entry. Status messages appear only when reported by compatible firmware.

| Field                                    | Cached value or display                          |
| ---------------------------------------- | ------------------------------------------------ |
| name                                     | Short and long names together.                   |
| short_name, long_name                    | Individual user names.                           |
| node_id, node_num                        | Meshtastic ID or numeric node number.            |
| hardware, role                           | user.hwModel or user.role.                       |
| power                                    | Battery and voltage together when available.     |
| battery, voltage                         | Individual power readings.                       |
| snr                                      | Signal-to-noise ratio.                           |
| hops                                     | Hop distance, including "direct" for zero hops.  |
| last_seen                                | Relative time since lastHeard.                   |
| status                                   | Cached status message.                           |
| public_key                               | Public key, Base64-encoded when stored as bytes. |
| channel_utilization, air_util_tx, uptime | Device metrics.                                  |
| channel, favorite                        | Cached channel index or favorite flag.           |
| latitude, longitude, altitude            | Cached position values.                          |

Additional leaf paths such as environmentMetrics.temperature and hostMetrics.freeMemory can be selected. Raw paths use their stored spelling, including camelCase. Availability depends on what the node has reported; selecting a field does not request it from the mesh.

Empty or malformed configured field lists fall back to defaults. Whole containers are not rendered. Recognized secret-bearing paths, including private keys, PSKs, passwords, and pairing or administrative secrets, are withheld even if configured. Public keys are intentionally available.

## Listing queries

Add the optional cap to the existing nodes configuration:

```yaml
plugins:
  nodes:
    active: true
    max_results: 20
```

The default is 20 nodes per reply; 0 lists all nodes. A per-command limit overrides the cap for one reply.

```text
!nodes
!nodes limit 50
!nodes 50
!nodes limit all
!nodes role client_mute
!nodes hardware rak4631,tbeam role client
!nodes sort snr desc limit 10
!nodes sort name asc
!nodes sort environmentMetrics.temperature
!nodes fields battery,uptime
!nodes hopsAway 2 sort lastHeard fields name,hops
!nodes help
```

Arguments can be combined in any order. There is no shell-style quoting syntax: values are whitespace-delimited tokens, with comma-separated alternatives for filters.

### Filters

Use `<field> <value>` to match a case-insensitive substring of the stored value. Alternatives mean any-of within a filter; separate filters combine with AND. For example, `hardware rak4631,tbeam role client` selects either hardware model whose role contains "client".

name checks short and long names. Boolean fields accept true/yes or false/no spellings. Byte-valued fields can be matched using their Base64 representation. Missing values do not match.

### Sorting and limits

Use `sort <field> [asc|desc]`. Numeric fields default high-to-low and text fields A-to-Z; asc and desc override the direction. Custom paths with observed numeric values also sort numerically. Missing and invalid numeric values stay last in both directions.

Filtering occurs before sorting and limiting. A truncated listing reports counts such as "Nodes: 3 of 7 matching (of 42 known)" and appends a count of nodes not shown. Without sort, the newest-first order is preserved.

### Per-listing fields

Use `fields a,b` to override configured display fields for one reply. Recognized aliases are case-insensitive; raw paths retain their stored spelling, including hopsAway and lastHeard. Filters and sorting may use fields that are not displayed.

Potentially secret-bearing query paths are rejected with usage text. Invalid limits, dangling keywords, and unknown filter or sort names also produce usage replies. `!nodes help` lists syntax and aliases.

Battery levels 0 and 101 render as "Powered" in battery and power output. This display convention does not change health calculations.

## Troubleshooting

An unavailable Meshtastic connection produces an error reply. An empty database and a query with no matches have distinct replies. For missing nodes or fields, check what is cached and whether the node has reported it.

See [Core Plugins](Core-Plugins) for mention settings and related commands.
