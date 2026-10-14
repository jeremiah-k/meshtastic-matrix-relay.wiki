# Plugin Development Guide

This guide takes you from a small local plugin to a tested, shareable community plugin. Start with a Matrix-only responder so you can learn loading, command handling, and replies without also debugging radio routing. Then add Meshtastic commands, private replies, storage, or scheduled work as needed.

Plugins inherit from `BasePlugin`, which provides configuration, logging, command parsing, messaging, storage, and lifecycle helpers. You supply a class named `Plugin`, its unique `plugin_name`, and two async message handlers. You do not need to create another Matrix client or radio connection.

- [Build your first plugin](#build-your-first-plugin).
- [Test it without a live Matrix server or radio](#test-without-a-live-server-or-radio).
- [Publish it as a community plugin](#publish-a-community-plugin).
- [Add mesh support](#complete-responder-example), [channel rules](#channel-and-dm-recipes), [storage](#persistent-data), or [scheduled tasks](#lifecycle-scheduling-and-priority).
- [Troubleshoot loading and commands](#troubleshooting).

## Build your first plugin

### 1. Prepare a development project

You need Python 3.11 or newer, a text editor, and a working MMRelay installation for the live checks. The unit tests below do not need a radio or Matrix account. The [plugin template](https://github.com/jeremiah-k/mmr-plugin-template) is an optional starting repository; use the examples here for the current API and messaging rules.

Create a project directory and an isolated environment for editing and testing:

```bash
mkdir simple-responder
cd simple-responder
python -m venv .venv
```

Activate it with `source .venv/bin/activate` on Linux/macOS, or `.\.venv\Scripts\Activate.ps1` in PowerShell, then install the development requirements:

```bash
python -m pip install mmrelay pytest pytest-asyncio
```

If PowerShell blocks the activation script, use `.\.venv\Scripts\python.exe` in place of `python` for the install and test commands; activation is a convenience, not a requirement.

Develop against the MMRelay version you intend to support. To test unreleased relay changes, install that checkout into this environment instead with `python -m pip install -e /path/to/meshtastic-matrix-relay`. This development environment is separate from a relay installed with pipx, uv, Docker, or the Windows executable; installing a package here does not install it into those runtimes.

### 2. Write a Matrix-only responder

Save this as `simple_responder.py` in your project directory:

```python
# simple_responder.py — first Matrix-only version
from nio import RoomSendError

from mmrelay.plugins.base_plugin import BasePlugin


class Plugin(BasePlugin):
    plugin_name = "simple_responder"

    @property
    def description(self):
        return "Reply to !hello, optionally followed by a name"

    def get_matrix_commands(self):
        return ["hello"]

    async def handle_meshtastic_message(
        self, packet, formatted_message, longname, meshnet_name
    ):
        return False  # This first version deliberately ignores radio traffic.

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
        if response is None or isinstance(response, RoomSendError):
            self.logger.warning("Could not send the hello reply")
        return True  # Own the command even if sending its reply failed.
```

What each part does:

- `Plugin` is the class the loader looks for; `plugin_name` identifies its configuration and data.
- `get_matrix_commands()` declares `hello` for dispatch and help. The command need not match the plugin's name, but it must be declared.
- Both handlers are required. Returning `False` from the unused mesh handler lets other plugins process that traffic.
- The shared parser handles arguments and the configured mention policy. Unrelated messages return `False` without sending anything.
- `formatted=False` sends the name as literal text, and `reply_to_event_id` threads the reply to the command.
- Returning `True` claims a recognized command. A failed reply is not permission to forward the command to the mesh.

### 3. Install the plugin locally

First run `mmrelay paths` using your relay's normal command and home overrides. Use the reported home, not the executable directory or an assumed current working directory. For a default Linux/macOS home, run these commands from your project:

```bash
PLUGIN_HOME="${MMRELAY_HOME:-$HOME/.mmrelay}"
mkdir -p "$PLUGIN_HOME/plugins/custom/simple_responder"
cp simple_responder.py "$PLUGIN_HOME/plugins/custom/simple_responder/"
```

For the default Windows data home, use PowerShell from the project directory:

```powershell
$pluginRoot = "$env:LOCALAPPDATA\mmrelay\plugins\custom\simple_responder"
New-Item -ItemType Directory -Force -Path $pluginRoot
Copy-Item .\simple_responder.py -Destination $pluginRoot
```

Adjust the destination if `mmrelay paths` reports another home. For Docker, copy into the host directory mounted at `/data`, under `plugins/custom/simple_responder/`; copying only into the container's temporary filesystem will not survive replacement.

The installed layout should be:

```text
MMRELAY_HOME/
├── config.yaml
└── plugins/
    └── custom/
        └── simple_responder/
            └── simple_responder.py
```

Add the following to the existing `custom-plugins` mapping in your relay's `config.yaml`; do not create duplicate top-level YAML keys:

```yaml
custom-plugins:
  simple_responder:
    active: true
    require_bot_mention: false
```

The directory name, configuration key, and `plugin_name` must agree. This explicit mention setting lets the tutorial accept bare `!hello` even if the core plugins section enables mentions globally. To require mentions instead, set it to `true` and select the bot's actual mention in your Matrix client before the command.

### 4. Start the relay and try it

Restart your relay using its usual command or service. The loaded-plugin log should include `simple_responder`. With `logging.level: debug`, its startup message includes `Plugin:simple_responder` and `Started with priority=100`.

In a mapped Matrix test room, try:

| Message | Expected result |
| --- | --- |
| `!hello` | A threaded `Hello from Matrix!` reply. |
| `!hello Alice` | A threaded `Hello, Alice!` reply. |
| `ordinary conversation` | No reply from this plugin. |
| `!other` | No reply from this plugin; another plugin may own that command. |

This version intentionally does nothing on the mesh. Once it works, edit the project copy, copy the changed module into the installed directory, and restart again. Keep only one enabled copy of the plugin: enabling the same name under custom and community sections is not an update strategy.

## Test without a live server or radio

Create `tests/test_simple_responder.py` beside the project module. These tests use the real command parser and handler, replacing only the outgoing Matrix send. The fixture gives the plugin an isolated home and configuration:

```python
# tests/test_simple_responder.py — tests for the first Matrix-only version
from types import SimpleNamespace
from unittest.mock import AsyncMock

import pytest

from mmrelay.plugins import base_plugin
from simple_responder import Plugin


@pytest.fixture
def plugin(tmp_path, monkeypatch):
    monkeypatch.setenv("MMRELAY_HOME", str(tmp_path))
    monkeypatch.setattr(base_plugin, "config", {
        "custom-plugins": {
            "simple_responder": {"active": True, "require_bot_mention": False}
        },
        "matrix_rooms": [],
    })
    return Plugin()


def event_for(body):
    return SimpleNamespace(
        body=body,
        event_id="$command",
        sender="@alice:example.org",
        source={"content": {"body": body, "msgtype": "m.text"}},
    )


@pytest.mark.asyncio
@pytest.mark.parametrize("body, reply", [
    ("!hello", "Hello from Matrix!"),
    ("!hello Alice", "Hello, Alice!"),
    ("unrelated conversation", None),
])
async def test_matrix_command(plugin, body, reply):
    plugin.send_matrix_message = AsyncMock(return_value=object())
    room = SimpleNamespace(room_id="!test:example.org")

    claimed = await plugin.handle_room_message(room, event_for(body), body)

    assert claimed is (reply is not None)
    if reply is None:
        plugin.send_matrix_message.assert_not_awaited()
    else:
        plugin.send_matrix_message.assert_awaited_once_with(
            room.room_id, reply, formatted=False, reply_to_event_id="$command"
        )


@pytest.mark.asyncio
async def test_failed_reply_still_claims_command(plugin):
    plugin.send_matrix_message = AsyncMock(return_value=None)
    room = SimpleNamespace(room_id="!test:example.org")

    assert await plugin.handle_room_message(room, event_for("!hello"), "!hello") is True


@pytest.mark.asyncio
async def test_first_version_ignores_mesh_traffic(plugin):
    assert await plugin.handle_meshtastic_message({}, "", "", "") is False
```

Run just this plugin's tests from the project directory:

```bash
python -m pytest tests/test_simple_responder.py -q -W error
```

Running pytest with `python -m` keeps the project directory importable, and `-W error` treats warnings as errors. Add tests for missing fields, aliases, mentions, disabled channels, and DM destinations as you add those features. Do not contact a live account or radio from unit tests. A direct handler test does not replace checking the relay's dispatch behavior in your mapped test room.

## Publish a community plugin

Once the local plugin and its tests work, put the project in its own Git repository. The root should contain the plugin module, a README with installation/configuration and supported MMRelay versions, and a license; keep tests in `tests/`. Add `requirements.txt` only if the plugin needs extra packages. Do not commit `.venv`, credentials, relay configuration containing secrets, or runtime data.

Create an empty repository on your chosen Git host, then, from the plugin project:

```bash
git init
git add simple_responder.py tests/test_simple_responder.py README.md LICENSE
git commit -m "Add simple responder plugin"
git remote add origin https://github.com/YourUsername/SimpleResponder.git
git push -u origin HEAD
git rev-parse HEAD
```

Replace the repository URL with your own. Copy the full commit SHA printed by `git rev-parse HEAD` into the configuration below; the placeholder is not a valid pin. To try the community installation, stop the relay and disable/remove the tutorial's custom entry before enabling this one:

```yaml
community-plugins:
  simple_responder:
    active: true
    require_bot_mention: false
    repository: https://github.com/YourUsername/SimpleResponder.git
    commit: "REPLACE_WITH_FULL_COMMIT_SHA"
    install_requirements: false
```

Restart MMRelay and repeat the live `!hello` checks. It clones the configured repository under its community plugin root. Keep development work in your original project checkout: editing the managed clone is not a durable way to maintain the plugin.

### Add dependencies deliberately

The responder needs no extra runtime dependencies. A plugin that generates QR codes, for example, could declare the tested package version in a root-level `requirements.txt`:

```text
segno==1.6.6
```

Install extra packages into your development environment to test them, then include the requirements file in the tested commit and update the deployed pin. Set `install_requirements: true` only after reviewing and trusting the plugin and its dependencies. Do not list development-only tools such as pytest as runtime requirements.

MMRelay normally installs dependencies into its persistent plugin dependency directory. Do not assume installation means running a system-wide `pip install` or always using `pipx inject`; the loader selects the target for the runtime. See [installation and configuration](#installation-and-configuration) for ref requirements, dependency policy, and Windows wheel limitations. Missing imports and blocked dependency sources should be investigated, not worked around by disabling security checks indiscriminately.

### Tag and release a tested version

From the plugin repository, commit and push the tested code, then create and push one annotated version tag:

```bash
git tag -a v1.0.0 -m "simple_responder v1.0.0"
git push origin v1.0.0
git rev-parse 'v1.0.0^{commit}'
```

Publish the corresponding GitHub release with the [GitHub CLI](https://cli.github.com/manual/gh_release_create):

```bash
gh release create v1.0.0 --verify-tag --generate-notes
```

`--verify-tag` requires the pushed tag to exist rather than creating one at an unintended default-branch revision. Add `--draft` to review notes before publication, or create the release through your Git host's web interface. These commands apply to your plugin repository, not the MMRelay repository.

Put the release's full commit pin and a copyable configuration example in the README and release notes. For an update, test the change, push it, create a new version tag, and publish its commit pin. Users deliberately change their pin and restart MMRelay. Do not move a published version tag to different code. Finally, submit the repository and compatibility information to the [Community Plugin List](Community-Plugin-List).

## Installation and configuration

On Linux and macOS, the runtime home defaults to `~/.mmrelay/`; Windows uses its application-data location. MMRELAY_HOME can select another location. The default configuration is config.yaml within that home.

| Kind      | Code location                                              | Configuration section |
| --------- | ---------------------------------------------------------- | --------------------- |
| Core      | Included in the MMRelay package.                           | plugins               |
| Custom    | `MMRELAY_HOME/plugins/custom/<plugin_name>/`               | custom-plugins        |
| Community | Repository cloned under `MMRELAY_HOME/plugins/community/`. | community-plugins     |

For custom plugins, match the directory name, configuration key, and class plugin_name. Community configuration keys should match plugin_name, although the cloned repository directory can have a different name. Use a unique name that does not collide with another plugin.

### Local custom plugin

Follow [the local installation walkthrough](#3-install-the-plugin-locally). The `channels` list is consulted by the complete example's mesh handler. Omit it to use mapped channels, or set it to `[]` to allow only DMs. The setting does not automatically filter every handler: plugin code must call `is_channel_enabled`.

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

After the Matrix-only version works, replace `simple_responder.py` with this version to add mesh commands and delivery feedback. It keeps the declared `hello` command, checks enabled mesh channels, sends DM replies back to the sender, and adds Matrix reactions. Mesh sends use the synchronous helper through `asyncio.to_thread`; they are not awaited directly. Keep the same configuration key and update your tests for the added behavior.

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

Do not set `is_core_plugin` for a custom or community plugin. BasePlugin initializes its configuration, logger, channels, and storage helpers. Override `__init__` only when extra state is needed, and call `super().__init__()`.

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

## Channel and DM recipes

The complete responder calls `is_channel_enabled` after deciding whether a packet is a DM to this relay. That check is essential: a `channels` setting does not filter arbitrary plugin code automatically. Use the `custom-plugins` section while developing locally, or `community-plugins` after deployment from a repository.

To respond on mapped channels, omit `channels`:

```yaml
custom-plugins:
  simple_responder:
    active: true
    # No channels setting: use the relay's mapped channels.
```

To restrict broadcasts to selected channels:

```yaml
custom-plugins:
  simple_responder:
    active: true
    channels: [0, 2]
```

To accept only DMs on the mesh:

```yaml
custom-plugins:
  simple_responder:
    active: true
    channels: []
```

DMs addressed to the relay pass the channel helper in all three cases. Your handler may still decline them; this is not an authorization rule. These settings do not restrict Matrix command permissions. Test from a disabled channel as well as an enabled one, then DM the relay and check that the reply is private. The complete example supplies the sender's ID as `destination_id` for a DM; omitting it would broadcast the response. A packet addressed to some other node must not be treated as a DM to this relay.

## A minimal observer

If you want to learn packet/event handling without sending replies, save this as `hello_world.py`, install it under `plugins/custom/hello_world/`, and enable `custom-plugins.hello_world.active`. Both handlers log that they ran and then decline the event so other plugins can continue:

```python
# hello_world.py — observe without owning commands or sending replies
from mmrelay.plugins.base_plugin import BasePlugin


class Plugin(BasePlugin):
    plugin_name = "hello_world"

    def get_matrix_commands(self):
        return []

    async def handle_meshtastic_message(
        self, packet, formatted_message, longname, meshnet_name
    ):
        self.logger.info("Hello world, Meshtastic")
        return False

    async def handle_room_message(self, room, event, full_message):
        self.logger.info("Hello world, Matrix")
        return False
```

The empty command list prevents claiming `!hello_world`. This example sees only events the relay offers to plugins, not every raw network event; it does not bypass room mappings, earlier consuming plugins, or relay filtering. Disable it after testing if the informational logs are noisy.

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

For a complete file operation, add this method inside your plugin class:

```python
    def save_report(self, text):
        from pathlib import Path

        reports = Path(self.get_plugin_data_dir("reports"))
        destination = reports / "latest.txt"
        destination.write_text(text, encoding="utf-8")
        self.logger.info("Saved report to %s", destination)
        return str(destination)
```

Call it from an async handler with `await asyncio.to_thread(self.save_report, report_text)`. A fixed filename avoids accepting filesystem paths from chat input. Inspect the returned path when locating the file, rather than assuming custom, community, and core plugins store files under the same root.

If an operator needs a different location, support an explicit per-plugin configuration key rather than changing the global working directory:

```python
    def get_report_directory(self):
        from pathlib import Path

        configured = self.config.get("data_directory")
        directory = (
            Path(configured).expanduser()
            if configured
            else Path(self.get_plugin_data_dir("reports"))
        )
        directory.mkdir(parents=True, exist_ok=True)
        return directory
```

```yaml
custom-plugins:
  simple_responder:
    active: true
    data_directory: ~/relay-reports
```

Use `get_report_directory()` in your file-writing method when enabling this option. The operator must choose a location writable by the relay's account and include it in backups; MMRelay's home migration cannot relocate arbitrary external plugin paths. Handle filesystem errors and validate configuration before using this pattern in a production plugin.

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

## Troubleshooting

| Symptom | Check first |
| --- | --- |
| Plugin absent from the loaded list | Confirm `active: true`, the right configuration section, and the home reported by `mmrelay paths`. For a custom directory plugin, match its directory name, config key, and `plugin_name`. |
| Module loads but no plugin is instantiated | Name the class `Plugin`, inherit from `BasePlugin`, and implement both async handlers. Look for an import or abstract-class error in the startup logs. |
| `ModuleNotFoundError` | Check the relay's runtime, not only your editor's virtualenv. For community dependencies, check the explicit ref, `install_requirements`, policy warnings, and the requirements file at the pinned commit. |
| Edited code does not take effect | Copy the edited project file into the custom plugin directory and restart, or push the community change and deliberately update its commit pin. Do not edit a managed clone and expect an update to preserve it. |
| `!hello` gets no Matrix reply | Test in a mapped room, check the bot's membership, and inspect `require_bot_mention`. Make sure `hello` is declared by `get_matrix_commands()` and that earlier plugins do not claim it. |
| Mesh command is ignored | The first tutorial version intentionally has no mesh support. With the complete responder, check text port, leading `!command`, enabled channels, and whether the packet is addressed to this relay. |
| DM reply appears publicly | Check `destination_id`: it must be the original sender, not absent and not the relay's own ID. Stop testing with sensitive text until this is corrected. |
| Queue accepted the reply but the radio user did not receive it | Queue acceptance is not an over-the-air acknowledgement. Inspect connection/transmission logs and test radio reachability separately. |
| File data seems missing | Log the value returned by `get_plugin_data_dir()`. Check the active home, plugin tier, service-account permissions, and any explicit external data directory. |
| Scheduled job never runs | Implement synchronous `background_job`, enable a valid schedule, and call `super().start()` if overriding `start`. Keep jobs bounded and use `on_stop` for cleanup. |

Before asking for help, include the MMRelay version, install method, plugin revision, sanitized plugin configuration, and the relevant startup/command error. Remove access tokens, passwords, pairing secrets, and private message contents. A minimal failing command and its expected result are more useful than an entire unsanitized relay log.
