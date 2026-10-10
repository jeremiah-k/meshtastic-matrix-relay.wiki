The remote_admin core plugin runs authorized mtjk administration commands against known remote mesh nodes from a dedicated Matrix room.

## Configure the admin room

```yaml
plugins:
  remote_admin:
    active: true
    admin_room: "!room_id:example.org"
    power_level: 50
    allow_destructive: false
    timeout: 120
    max_output_chars: 2000
```

Use the room's internal ID, not an alias, and invite the bot. The plugin declares it as a plugin-owned room, so it needs no matrix_rooms entry. Messages in an unmapped admin room are handled by the plugin and are not bridged to the mesh. Keep it separate from mapped relay rooms if ordinary chat must never be transmitted.

Only senders at or above power_level may execute commands. The default is 50, evaluated using Matrix room power levels. A bot mention is not required by default in this dedicated room; require_bot_mention can override that behavior.

## Commands

```text
!admin help
!admin --dest !a4bf9d0c --get lora.region
!admin --dest !a4bf9d0c --request-connection-status
!admin --dest !a4bf9d0c --reboot
```

--dest is required and must identify a remote node in the relay's database. The relay's own node, local and broadcast aliases, zero, and unknown nodes are refused. Being known does not authorize the node to accept administration; configure its Meshtastic admin permissions separately.

Commands are parsed and dispatched in-process against the existing connection. This is not a shell and does not start an arbitrary CLI subprocess. The executor allows specific read-only and routine verbs, rejects connection and interactive flags, and gates destructive verbs behind allow_destructive. Consult the installed command's help and error replies for accepted flags.

Destructive operations include factory resets, node-database wipes, GPIO writes, and channel URL changes. Routine verbs can also affect service: rebooting interrupts a remote node even though it does not require allow_destructive.

## Execution and replies

- One command executes at a time; a second request while busy is refused rather than run concurrently.
- timeout defaults to 120 seconds and bounds supported mtjk waits, including a user-supplied --timeout. It does not forcibly kill a Python worker or guarantee an arbitrary blocking operation returns by the deadline.
- Replies capture CLI diagnostics and results, with max_output_chars limiting displayed output. The default is 2000 characters.
- Successful dispatch or acknowledgement does not guarantee independently verified final device state. Check subsequent reads or the target when the result matters.

## Room and credential handling

Admin replies can contain device configuration or other sensitive output. Choose room membership, encryption settings, power levels, and retention accordingly. Room power levels authorize the Matrix sender; they do not replace the target's Meshtastic authorization.

See [Core Plugins](Core-Plugins) for related plugins and the [Plugin Development Guide](Plugin-Development-Guide) for the plugin-owned-room contract.
