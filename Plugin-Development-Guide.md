MMRelay plugins receive Matrix events or decoded Meshtastic packets, perform work, and optionally send replies. BasePlugin provides shared parsing, configuration, messaging, storage, and lifecycle helpers.

Use Python 3.11 or newer and the same MMRelay environment that will load the plugin. Start with a local custom plugin, then publish a community repository when it is ready to share. See [Core Plugins](Core-Plugins) for built-in examples.

## Installation and configuration

On Linux and macOS, the runtime home defaults to `~/.mmrelay/`; Windows uses its application-data location. MMRELAY_HOME can select another location. The default configuration is config.yaml within that home.

| Kind      | Code location                                              | Configuration section |
| --------- | ---------------------------------------------------------- | --------------------- |
| Core      | Included in the MMRelay package.                           | plugins               |
| Custom    | `MMRELAY_HOME/plugins/custom/<plugin_name>/`               | custom-plugins        |
| Community | Repository cloned under `MMRELAY_HOME/plugins/community/`. | community-plugins     |

For custom plugins, match the directory name, configuration key, and class plugin_name. Community configuration keys should match plugin_name, although the cloned repository directory can have a different name. Use a unique name that does not collide with another plugin.

### Local custom plugin

Save the complete example below as simple_responder.py, then install it:

```bash
PLUGIN_HOME="${MMRELAY_HOME:-$HOME/.mmrelay}"
mkdir -p "$PLUGIN_HOME/plugins/custom/simple_responder"
cp simple_responder.py "$PLUGIN_HOME/plugins/custom/simple_responder/"
```

Enable it in the existing configuration:

```yaml
custom-plugins:
  simple_responder:
    active: true
    channels: [0]
```

The channels list is consulted by the example's mesh handler. Omit it to use mapped channels, or set it to [] to allow only DMs. The setting does not automatically filter every handler: plugin code must call is_channel_enabled.

### Community repository

A community repository holds the plugin module and, optionally, requirements.txt. MMRelay clones active repositories during loading:

```yaml
community-plugins:
  simple_responder:
    active: true
    repository: https://github.com/YourUsername/SimpleResponder.git
    commit: "0123456789abcdef0123456789abcdef01234567"
    install_requirements: false
```

Replace the example URL and hash with your repository and an actual commit. Ref precedence is commit, then tag, then branch. Prefer a full commit pin for reproducible deployments; tags can be moved and branches follow updates. Change the pin and restart/reload to deploy an update. Plugin bytecode caches are cleared before loading updated modules.

Community plugins run in the relay process with its permissions. Use trusted sources. Repository URLs are validated against the supported host policy; the default allowed hosts are GitHub, GitLab, Codeberg, and Bitbucket.

Dependency installation is disabled by default. Opt in with install_requirements: true only when needed and trusted. An explicit commit, tag, or branch is required for automatic dependency installation; tag and branch refs produce warnings. Installation is tracked per resolved commit, effective requirements, and install target. Custom plugins can retry a missing dependency automatically, although the import name may differ from its distribution name; install those dependencies explicitly when necessary. See the repository's [plugin-loading implementation](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/src/mmrelay/plugin_loader.py) for environment and dependency-policy details.

### Windows executable dependencies

The Windows installer bundles a private Python/pip runtime matching the frozen application's Python version and architecture. No separate Python installation is required. Git must be available on PATH to clone community repositories. Community dependency installs retain the same security opt-in and explicit-ref requirements.

Frozen dependency installs request compatible prebuilt wheels, including Windows native-extension wheels. Dependencies are staged before being merged into `MMRELAY_HOME/plugins/deps/<Python-ABI>-<platform>/`, persist across restarts, and remain separate across Python ABI upgrades. System Python configuration does not redirect the private installer. File-based custom plugins use this runtime for missing-dependency retries as well.

Source-only dependencies are unsupported by the executable; use a pip/pipx installation with the required build tools for those plugins. The private runtime is an installation tool, not a sandbox: plugins and dependencies run trusted code with the relay's permissions.

## Complete responder example

This plugin exposes hello rather than relying on its plugin_name as the command. It declares that name for Matrix command ownership and help, uses the shared parsers, checks mesh channels, and sends DM replies back to the sender. Mesh sends use the synchronous helper through asyncio.to_thread; they are not awaited directly.

```python
import asyncio

from meshtastic import BROADCAST_NUM
from nio import RoomSendError

from mmrelay.plugins.base_plugin import BasePlugin


class Plugin(BasePlugin):
    plugin_name = "simple_responder"

    @property
    def description(self):
        return "Reply to !hello on Matrix or the mesh"

    def get_matrix_commands(self):
        return ["hello"]

    def get_mesh_commands(self):
        return ["hello"]

    async def handle_meshtastic_message(
        self, packet, formatted_message, longname, meshnet_name
    ):
        decoded = packet.get("decoded")
        if not isinstance(decoded, dict):
            return False
        if decoded.get("portnum") not in (1, "TEXT_MESSAGE_APP"):
            return False
        parsed = self.parse_mesh_bang_command(
            decoded.get("text") or "", self.get_mesh_commands()
        )
        if parsed is None:
            return False

        channel = packet.get("channel", 0)
        is_dm = await asyncio.to_thread(self.is_direct_message, packet)
        if not is_dm and packet.get("to") not in (None, BROADCAST_NUM):
            return False
        if not self.is_channel_enabled(channel, is_direct_message=is_dm):
            return False
        destination = packet.get("fromId") or packet.get("from")
        if is_dm and destination is None:
            self.logger.warning("Cannot reply to a DM without a sender")
            return True

        queued = await asyncio.to_thread(
            self.send_message,
            text="Hello from Meshtastic!",
            channel=channel,
            destination_id=destination if is_dm else None,
            reply_id=packet.get("id"),
        )
        if not queued:
            self.logger.warning("Could not queue the hello reply")
        return True

    async def handle_room_message(self, room, event, full_message):
        parsed = self.get_matching_matrix_command_with_args(event)
        if parsed is None:
            return False
        _command, args = parsed
        message = f"Hello, {args}!" if args else "Hello from Matrix!"
        response = await self.send_matrix_message(
            room.room_id,
            message,
            formatted=False,
            reply_to_event_id=event.event_id,
        )
        failed = response is None or isinstance(response, RoomSendError)
        if failed:
            self.logger.warning("Could not send the Matrix hello reply")
        await self.send_matrix_reaction(
            room.room_id, event.event_id, "❌" if failed else "✅"
        )
        return True
```

Do not set is_core_plugin for a custom or community plugin. BasePlugin initializes its configuration, logger, channels, and storage helpers. Override **init** only when extra state is needed, and call super().**init**().

Restart MMRelay and inspect the loaded-plugin logs. Send !hello from a permitted mesh channel and from a DM, then test Matrix with the configured mention policy. A successful queue result confirms acceptance by the relay queue, not over-the-air delivery.

## Command ownership and return values

Implement both async handlers, returning False from an unsupported interface. Return False for unrelated traffic or when intentionally declining it; return True when the plugin claims an event, including a handled error. An observer that records telemetry without consuming it should return False.

Declare Matrix commands in get_matrix_commands without a leading !. By default, BasePlugin declares plugin_name. If the handler recognizes a different name without declaring it, the dispatcher cannot consistently identify command ownership or advertise it in help.

A recognized Matrix plugin command is consumed even if its handler fails or returns False. Do not depend on failure to forward that command to the mesh. Log failures and provide a user-facing error reply where possible; raising alone does not give the user an explanation.

### Matrix parsing and mentions

Use get_matching_matrix_command_with_args(event), which returns (command, args) or None. It shares command and mention parsing with matches and argument extraction. Avoid implementing a separate regex over full_message or copying the parser implementation into your plugin.

Core plugins require mentions by default; custom and community plugins do not. Per-plugin require_bot_mention takes precedence over the section's setting. A section without its own global setting can inherit the plugins setting for compatibility. Use get_require_bot_mention if calling a lower-level command helper.

### Mesh parsing and DMs

Use parse_mesh_bang_command(text, commands) for a leading !command. It returns a canonical command name and trimmed arguments, or None. Matching is case-insensitive. Use allow_anywhere=True only when matching commands within ordinary text is intentional.

is_direct_message(packet) tests whether the packet is addressed to the relay's node ID, not whether it is any non-broadcast packet. It may need the Meshtastic connection, so avoid blocking the event loop while calling it.

is_channel_enabled(channel, is_direct_message=True) permits a DM regardless of channels. That is a helper policy, not authorization or proof that all plugins respond to DMs. Your handler still chooses whether to accept it. A reply to a DM must supply the sender as destination_id; omitting it broadcasts the reply.

## Messaging helpers

| Helper                                                                        | Calling convention                                                    | Result                                                                    |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| send_message(text, channel=0, destination_id=None, reply_id=None)             | Synchronous; use asyncio.to_thread from async code when it may block. | Boolean indicating queue acceptance.                                      |
| send_matrix_message(room_id, message, formatted=True, reply_to_event_id=None) | Await it.                                                             | Matrix send response, error response, or None if a client is unavailable. |
| send_matrix_reaction(room_id, event_id, emoji)                                | Await it.                                                             | Feedback reaction; not a delivery acknowledgement.                        |

Use reply_id for a mesh packet reference and reply_to_event_id for a Matrix reply. formatted=False sends literal text without Markdown conversion. Matrix messages and reactions use the relay's unverified-device policy in encrypted rooms. Prefer these helpers over a module-global client or a separate connection owned by the plugin. connect_meshtastic is synchronous; access it through asyncio.to_thread in async handlers when necessary.

Queue pacing is controlled by meshtastic.message_delay. get_response_delay exposes the configured, minimum-clamped delay if a plugin needs to space a sequence of responses. Do not add sleeps to every single reply or use blocking time.sleep inside async handlers.

## Persistent data

Use BasePlugin storage methods rather than accessing the relay's SQLite tables directly. Values must be JSON-serializable:

```python
record = {"time": 1700000000, "value": 42}
self.store_node_data("!a4bf9d0c", record)  # Append a record.
records = self.get_node_data("!a4bf9d0c")  # List, or [] if absent.
self.set_node_data("!a4bf9d0c", [record])  # Replace the stored list.
self.delete_node_data("!a4bf9d0c")  # Delete this node's plugin data.
```

store_node_data appends; set_node_data replaces. Both trim lists to max_data_rows_per_node, whose base default is 100. Set that class attribute to suit the history needed; BasePlugin does not apply a configuration override for it automatically. get_data returns raw database rows across nodes rather than already-decoded records. set_node_data(..., raise_on_error=True) is available when the caller must distinguish failed writes.

For files, use the returned path rather than assuming a directory layout:

```python
from pathlib import Path

export_dir = Path(self.get_plugin_data_dir("exports"))
(export_dir / "latest.txt").write_text("Example export", encoding="utf-8")
```

The helper returns a string and creates the directory. File data lives in the plugin's tier-specific data directory, such as `MMRELAY_HOME/plugins/custom/simple_responder/data/`, not a shared `data/plugins` directory. Plugin code and data can have different backup and update requirements.

Move substantial database or file I/O out of the event loop. Shared data accessed by scheduler jobs and async handlers needs an explicit concurrency policy.

## Lifecycle, scheduling, and priority

BasePlugin.start registers an optional schedule for a synchronous background_job. Call super().start() if overriding it. Use on_stop for cleanup; BasePlugin.stop clears scheduled jobs and invokes that hook.

```python
def background_job(self):
    self.logger.info("Periodic responder maintenance")
```

```yaml
custom-plugins:
  simple_responder:
    active: true
    schedule:
      minutes: 30
```

Supported intervals are seconds, minutes, and hours. at can accompany minutes or hours using the schedule library's corresponding time format. Jobs run on the shared scheduler thread; keep them bounded so one plugin does not stall other jobs. Do not make background_job an async function and expect the scheduler to await it.

Plugins run in ascending priority order: lower numbers run first. The base default is 100; debug uses 1. A class attribute or per-plugin priority configuration can override the default. A consuming handler can prevent later handlers from seeing the event, so change priorities deliberately.

## Plugin-owned Matrix rooms

A plugin can declare rooms that are not ordinary mesh mappings:

```python
handles_unmapped_rooms = True


def get_unmapped_room_ids(self):
    return ["!plugin_room:example.org"]
```

These are class-level declarations and methods of your Plugin subclass. The dispatcher uses declared internal room IDs for invite/join handling and routes unmapped-room events to eligible plugins. It does not turn an unmapped room into a mesh bridge. The plugin must still validate the room and implement sender authorization; opting in does not authorize every event or sender.

The relay collects declarations off the event loop and attempts startup joins, skipping rooms already joined through matrix_rooms. A failed plugin-room join is logged and does not stop the mapped relay or other plugin-room joins. Live invites use the exact internal room ID; mutable aliases cannot grant plugin ownership.

When multiple plugins declare the same room, handlers run in priority order until one returns True. A decline or isolated handler exception allows the next owner to run; a claimed event stops dispatch.

See [Meshtastic CLI Plugin](Meshtastic-CLI-Plugin) for an implementation with a dedicated room and power-level gate.

## Verification and publishing

Before sharing a plugin, verify:

- Unrelated messages are ignored and declared commands match the handler's parser.
- Required mentions, aliases, arguments, and malformed commands behave as intended.
- Broadcasts use the incoming channel, DMs reply privately, and disabled channels do not produce replies.
- Queue rejection, Matrix errors, missing clients, and absent packet fields are handled without forwarding a claimed command as ordinary chat.
- Storage survives restart, history bounds are correct, and scheduled work stops cleanly.

Use mocks for external services and radio sends, while exercising the real parsers and handler decisions. The repository's [testing guide](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/dev/TESTING_GUIDE.md) describes its conventions.

Publish a release or tag for human-readable versions and provide the corresponding commit pin in your README. Users update that pin intentionally. Link shared plugins from the [Community Plugin List](Community-Plugin-List), and ask for help in [#mmrelay:matrix.org](https://matrix.to/#/#mmrelay:matrix.org).
