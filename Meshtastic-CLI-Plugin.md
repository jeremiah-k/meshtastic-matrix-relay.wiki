The meshtastic_cli core plugin runs authorized [mtjk](https://github.com/jeremiah-k/mtjk) administration commands against known remote mesh nodes from a dedicated Matrix room.

## Configure the admin room

```yaml
plugins:
  meshtastic_cli:
    active: true
    admin_room: "!room_id:example.org"
    power_level: 50
    allow_destructive: false
    timeout: 120
    max_output_chars: 2000
```

Use the room's internal ID, not an alias, and invite the bot; the relay joins the room at startup and when invited, so an invite sent while the relay is down is picked up at the next start. Room IDs are opaque: rooms at version 12 and newer have domain-less IDs, while older rooms carry a :server suffix — copy the ID exactly as your client shows it and never append or strip a suffix, since the value must byte-match the room's actual ID. The plugin declares it as a plugin-owned room, so it needs no matrix_rooms entry. Messages in an unmapped admin room are handled by the plugin and are not bridged to the mesh. Keep it separate from mapped relay rooms if ordinary chat must never be transmitted; if the same room also appears in matrix_rooms, its messages relay to the mesh and the plugin logs a warning about the overlap at startup. The room can be encrypted — with E2EE enabled the bot still reads its messages.

Only senders at or above power_level may execute commands. The default is 50, evaluated using Matrix room power levels. Rooms at version 12 and newer grant their creator intrinsic, undemotable power that no users-map entry can express (an empty users map is normal there — Element's Creator badge shows the same rule); the plugin authorizes the room creator accordingly. A bot mention is not required by default in this dedicated room; require_bot_mention can override that behavior.

Authorization checks fresh room state for each command. Removing a sender's power-level override revokes access even if nio retains the entry in its room cache. If room state cannot be fetched, the command is refused. Help remains available without execution permission.

## Commands

```text
!meshtastic help
!meshtastic --dest !a4bf9d0c --get lora.region
!meshtastic --dest !a4bf9d0c --request-connection-status
!meshtastic --dest !a4bf9d0c --reboot
```

--dest is required and must identify a remote node in the relay's database. The relay's own node, local and broadcast aliases, zero, and unknown nodes are refused. Being known does not authorize the node to accept administration; its Meshtastic admin permissions govern that (see Remote node requirements below).

Some verbs depend on the firmware running on the remote node, not on the command being understood by the relay. --request-connection-status and --get-ui-config ask for admin messages that firmware 2.8 introduced; a node on older firmware answers nothing, so the command times out and returns exit code 1 with an error reply — `No device connection status response received` or `No device UI configuration response received` — rather than empty output. Other verbs in the allow tables may carry the same dependency; the reply names the capability the node was missing.

Commands are parsed and dispatched in-process against the existing connection. This is not a shell and does not start an arbitrary CLI subprocess. The executor allows specific read-only and routine verbs, rejects connection and interactive flags, and gates destructive verbs behind allow_destructive. Consult the installed command's help and error replies for accepted flags.

Put flags before the operands of multi-value arguments such as --set: mtjk's parser would read `--set owner --dry-run` as setting the owner to the literal string `--dry-run`, so MMRelay refuses a line whose flags were swallowed as values instead of silently running a different command. --dry-run is accepted only alongside --set, and only when the installed mtjk embedded API advertises it; otherwise it is refused rather than emulated.

Destructive operations include factory resets, node-database wipes, GPIO writes, and channel URL changes. Routine verbs can also affect service: rebooting interrupts a remote node even though it does not require allow_destructive.

Generic field writes enforce the same destructive tier: --set writes to lora, security, bluetooth, network, mqtt, and serial require allow_destructive: true, as do --ch-set changes to psk, name, or role. This includes pairing credentials, WiFi/MQTT credentials, and serial-console settings. The gate uses mtjk's own normalization, including leading underscores, camelCase names, and whitespace around dotted components. Other routine writes remain allowed; allow_destructive: false is not a read-only mode.

power_level must be positive. Zero, negative, and invalid values fall back to 50, so a zero threshold cannot accidentally grant command authority to ordinary room members.

## Execution and replies

- One command executes at a time; a second request while busy is refused rather than run concurrently. Cancelling a Matrix request does not release the single-command guard until the in-flight radio operation finishes.
- A command arriving during reconnection or shutdown, or without a ready relay-owned connection, is refused promptly. The worker never starts its own transport; commands can execute after the relay reconnects.
- timeout defaults to 120 seconds and bounds supported mtjk waits, including a user-supplied --timeout, which tunes the budget rather than bypassing it. It does not forcibly kill a Python worker or guarantee an arbitrary blocking operation returns by the deadline.
- A command is acknowledged with ⏳ and completes with ✅ or ❌ plus the exit code and captured plain-text output, truncated to max_output_chars (default 2000 characters). The remote node's text is never interpreted as HTML.
- Help, refusals, and command output use the same unverified-device policy as relay messages and reactions, so an encrypted admin room can receive replies when members have unverified devices.
- Every invocation is audited with the sender, a SHA-256 fingerprint of the command, and the outcome; raw arguments are not logged because they can contain join URLs or other credentials.
- Successful dispatch or acknowledgement does not guarantee independently verified final device state. Check subsequent reads or the target when the result matters.

If backend transport I/O never returns, the plugin stays busy until the relay process is restarted. The guard must remain held while its worker runs to prevent overlapping radio commands. A cancelled handler drains its worker but can omit the final Matrix reply.

If a plugin-owned room cannot be joined at startup, the relay logs the failure and continues joining other rooms and serving mapped relay traffic. Invite handling can retry when the bot is invited later.

MMRelay pins a published mtjk release with embedded command API version 1. Install the relay's declared dependency; do not install upstream meshtastic in the same environment because it shares the Python package namespace.

## Remote node requirements

Every admin request is PKI-encrypted: mtjk sends it under the destination's public key, and firmware authorizes it against the target's `security.admin_key` list. A node whose list omits the relay node's public key refuses the request — the reply carries `ERROR: RequestRejectedError: PKI_FAILED` when the router rejects it, and otherwise the command ends in a timeout. mtjk obtains the admin session passkey automatically, so nothing has to be configured on the relay itself.

Authorize the relay once per target node with [mtjk](https://github.com/jeremiah-k/mtjk) against that node directly, because a node that does not yet trust the relay cannot be commanded by the relay:

1. Read the relay node's public key with `meshtastic --get security.public_key`, running on the relay host or from a console attached to the relay's radio.
2. Connect mtjk to the target node and confirm you reached the right radio: `meshtastic --info` prints the connected node's configuration. Choose the transport that reaches it — serial is the default, `--port /dev/ttyUSB0` names a specific port, `--ble` selects a Bluetooth device (`--ble-scan` lists what is in range), and `--tcp <address>` or `--tcp <address>:4403` reaches a networked node. The transports are mutually exclusive, and each one works with the remaining steps unchanged.
3. Add the key on the target with `meshtastic --set security.admin_key base64:<key>`, using the same transport flag. An admin key is a public key, not a secret, and `0x<hex>` is accepted for the same value. Firmware stores at most three entries, so retire a key you no longer want instead of accumulating them.
4. Confirm from the admin room with a read-only command such as `!meshtastic --dest !a4bf9d0c --get lora.region`. A timeout or a `PKI_FAILED` reply means the target still does not list the relay's key.

Firmware also keeps a legacy path that accepts unencrypted admin messages on a channel named admin when the target enables `security.admin_channel_enabled`. It is off by default, untested with this relay, and not recommended; PKI authorization is the supported route.

## Room and credential handling

Admin replies can contain device configuration or other sensitive output. Choose room membership, encryption settings, power levels, and retention accordingly. Room power levels authorize the Matrix sender; they do not replace the target's Meshtastic authorization.

See [Core Plugins](Core-Plugins) for related plugins and the [Plugin Development Guide](Plugin-Development-Guide) for the plugin-owned-room contract.
