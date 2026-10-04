The mesh_beacon core plugin enables firmware listening, saves received Mesh Beacon invitations, and makes them available in Matrix. It preserves the node's broadcast message, targets, offers, and other beacon settings. Configure broadcasting with a compatible Meshtastic client or administrative tooling, rather than broadcast options in this plugin's configuration.

Receiving an invitation does not join that mesh, change the relay's preset, or forward ordinary messages between presets. Firmware must receive and decode the beacon; MMRelay does not scan other presets.

## Requirements

- Enable the mesh_beacon core plugin.
- Firmware exposing Mesh Beacon configuration and an mtjk client schema that recognizes it and decodes received invitations.
- A room mapped to the receive channel, or a configured relay_channel mapped to the room where invitations should appear.

Support is checked from the connected device's configuration and installed client schema. A firmware version number alone does not establish compatibility. Unsupported radios produce a listener warning; no broadcast configuration is synthesized.

## Enable the listener

Add mesh_beacon to the existing plugins mapping:

```yaml
plugins:
  mesh_beacon:
    active: true
    announce: true
    announce_repeats: false
    qr_label: true
    # relay_channel: 0
```

At startup and after a ready reconnection, the plugin sets the firmware listen flag if needed. Other flags and all broadcast settings are preserved. Logs distinguish listener enablement submitted to the radio from a listen flag that is already set; a configuration write is not proof of reception.

| Option           | Default | Behavior                                                                                                                                                                           |
| ---------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| active           | false   | Load the plugin, enable listening, and handle invitations and commands.                                                                                                            |
| announce         | true    | Announce new or changed invitations in their routed rooms. History is saved even when announcements are disabled.                                                                  |
| announce_repeats | false   | Announce every repeat instead of suppressing unchanged announcements.                                                                                                              |
| relay_channel    | Omitted | Route announcements by the receive channel. When set, use this mapped channel for announcements and a room that can list all captured invitations. This does not retune the radio. |
| qr_label         | true    | Caption QR images with available channel, preset, and frequency-slot details.                                                                                                      |

Configure broadcast targets, offers, messages, and intervals on the node with compatible administrative tooling. The plugin settings above control listening, invitation announcements, and display.

## Commands

Core Matrix mention rules apply. These examples omit the mention for readability. `!mesh_beacon` is an alias for `!beacons`.

| Command               | Result                                                                                |
| --------------------- | ------------------------------------------------------------------------------------- |
| `!beacons`            | List saved invitations visible in this room, newest first.                            |
| `!beacons show ID`    | Show the channel, PSK, available radio settings, sender, signal, and receive history. |
| `!beacons url ID`     | Produce a Meshtastic share URL and equivalent --seturl command.                       |
| `!beacons qr ID`      | Upload a QR code for the same share URL.                                              |
| `!beacons dismiss ID` | Hide one invitation from this room; requires room moderation permission.              |
| `!beacons clear`      | Hide all visible invitations from this room; requires room moderation permission.     |

Use an ID from the list. Listed invitation numbers also work as selectors; IDs avoid ambiguity when the list changes.

## History and room visibility

The plugin persists up to 20 invitation records and reloads them at startup. Invitations are tracked by sender and offered channel name. Repeated receptions update the time, count, and signal. A changed payload becomes eligible for announcement again and clears its room dismissals.

By default, a mapped room sees invitations received on its channel. A room mapped to relay_channel can see all captured invitations. An unmapped room has no visible history. Invitations can be captured even if no room is available for announcements.

Dismiss and clear require the sender to have Matrix room redaction permission. They hide records from that room, preserve visibility elsewhere, and do not redact messages or QR images already sent. Unchanged repeats do not undo a dismissal.

## Share URLs, QR codes, and credentials

Details, share URLs, and QR codes expose the advertised channel credentials to the room. Automatic announcements summarize invitations without printing the PSK. Make the room audience appropriate for those invitations.

Generating a URL or QR code does not apply it to the relay node. A user must deliberately import it with a compatible client. The equivalent --seturl command replaces the destination node's channel set and can retune its radio; inspect the settings before applying it.

URLs use the offered channel and available advertised radio settings. If region or preset is omitted, captured receiver settings can supply a fallback. Check that fallback against the intended mesh. Position sharing is disabled in the generated channel settings rather than copied from the offer.

## Troubleshooting and shutdown

- If there are no invitations, check firmware/client capabilities, the sender's broadcast setup, and the receiver's preset and channel settings. Enabling this plugin does not trigger a remote broadcast.
- If invitations are captured but not announced, check announce, mapped channels, relay_channel, room access, and dismissals.
- If a QR upload fails, inspect the error reply and use the URL command when available.

Setting active to false stops plugin management and commands. It does not clear persistent firmware listen or broadcast flags. Disable those on the node with a compatible client when required.
