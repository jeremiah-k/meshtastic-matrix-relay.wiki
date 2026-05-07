# Plugin Development Guide

Welcome to the M<>M Relay Plugin Development Guide! This document will get you started with writing plugins for the relay system. Whether you want to add weather reports, track telemetry data, or create custom commands, this guide will show you how to extend the relay's functionality with your own plugins.

We'll cover everything from setting up your development environment to creating and deploying your first plugin. The examples are practical and ready to use, so you can start building right away.

## Changes in v1.0

With the release of v1.0, there are some important changes to plugin development:

- **Unified Runtime Home**: MMRelay stores runtime data under `MMRELAY_HOME` (default `~/.mmrelay/`), including plugin files.
  - Core plugins: Included in the package
  - Community plugins: Synced automatically by MMRelay
  - Custom plugins: Manual plugins under `MMRELAY_HOME/plugins/custom/`

- **Standardized Data Storage**: Plugin data should be stored in standardized locations:
  - Database data: Use `BasePlugin` methods like `store_node_data()` and `get_node_data()`
  - File data: Use `self.get_plugin_data_dir()` to get `MMRELAY_HOME/data/plugins/<plugin_name>/` (default `~/.mmrelay/data/plugins/<plugin_name>/`)

- **Absolute Imports**: The codebase now uses absolute imports. When developing plugins, you should use:

  ```python
  from mmrelay.plugins.base_plugin import BasePlugin
  from mmrelay.matrix_utils import bot_command
  ```

- **Matrix Client Usage**: Use the `send_matrix_message()` method from `BasePlugin` for sending Matrix messages. This method handles client initialization and error checking automatically. When responding to a command, pass `reply_to_event_id=event.event_id` so the response appears as a reply to the triggering message in Matrix clients.

- **Configuration Path**: Configuration is stored at `MMRELAY_HOME/config.yaml` (default `~/.mmrelay/config.yaml`)

- **Separate Ref Parameters**: Community plugins support `commit:`, `tag:`, and `branch:` parameters in config.yaml (`commit` is the safest option; precedence is `commit > tag > branch`).

- **Per-Plugin Dependency Installation**: Community plugin dependencies are disabled by default. Set `install_requirements: true` only for trusted plugins; commit pins are preferred, and explicit branch/tag refs are allowed with warnings.

- **Improved Error Handling**: Better error messages and logging for plugin loading issues, with specific guidance for resolving dependency problems.

## Plugin Installation Methods

There are two ways to install plugins in MMRelay, each with different setup requirements:

### Community Plugins (Recommended)

- **What they are**: Plugins hosted in Git repositories (GitHub, GitLab, etc.)
- **Installation**: Automatic - MMRelay clones the repository for you
- **Directory structure**: Managed automatically by MMRelay
- **Configuration**: Use `community-plugins` section in config.yaml
- **Config key mapping**: The key under `community-plugins` should match the plugin class `plugin_name`; the on-disk repo directory name may differ
- **Update behavior**:
  - `commit`: Pins to an exact commit (recommended)
  - `tag`: Pins to a tag (tags can be retargeted)
  - `branch`: Moving target, not recommended in production
- **Best for**: Sharing plugins and reproducible pinned deployments

> **Security note**: Community plugins run in the same MMRelay process and inherit its permissions. Use trusted sources and prefer commit-pinned refs.

**Example configuration:**

```yaml
community-plugins:
  my_plugin: # Should match plugin_name in your Plugin class
    active: true
    repository: https://github.com/username/my-plugin.git
    commit: 0123456789abcdef0123456789abcdef01234567
    install_requirements: true # Optional; commit pins preferred
```

### Custom Plugins (Manual Installation)

- **What they are**: Plugins you install manually on your system
- **Installation**: Manual - you create the directory and place plugin files
- **Directory structure**: `MMRELAY_HOME/plugins/custom/<plugin_name>/` (default `~/.mmrelay/plugins/custom/<plugin_name>/`)
- **Configuration**: Use `custom-plugins` section in config.yaml
- **Best for**: Private plugins, local development, one-off customizations

**Example setup:**

```bash
# Create the plugin directory (must match config name)
PLUGIN_HOME="${MMRELAY_HOME:-$HOME/.mmrelay}"
mkdir -p "$PLUGIN_HOME/plugins/custom/my_plugin"

# Copy your plugin file into the directory
cp my_plugin.py "$PLUGIN_HOME/plugins/custom/my_plugin/"
```

**Example configuration:**

```yaml
custom-plugins:
  my_plugin: # Must match directory name exactly
    active: true
```

**Important**:

- For custom plugins, the config key (`my_plugin`) must match both the directory name and the `plugin_name` attribute in your plugin class.
- For community plugins, the config key should also match `plugin_name`, even though the cloned folder name is based on the repository URL (`<repo_name>`).

## Prerequisites

To develop plugins for M<>M Relay, you'll need:

- Python 3.10+
- A working installation of the M<>M Relay application
- Familiarity with Python and some experience with asynchronous programming (if you're new to these, this is a good way to learn!)
- A text editor or IDE (e.g., VS Code, PyCharm. I prefer [VSCodium](https://vscodium.com/))

## Understanding the Plugin System

Plugins in M<>M Relay are Python classes that extend what the relay can do. Think of them as mini-applications that can:

- Respond to commands from Meshtastic devices or Matrix rooms
- Store and retrieve data about nodes and users
- Send automated responses or notifications
- Process telemetry data and generate reports

All plugins inherit from a shared base class called `BasePlugin`, which provides the essential tools you need: logging, data storage, message handling, and configuration management.

### Structure of the Base Plugin

The `BasePlugin` is designed to provide a consistent interface for all plugins. Here's a quick look at some of its important features:

- **Logging**: Each plugin has its own logger (`self.logger`) to help with tracking actions and debugging.
- **Data Storage**: Methods like `store_node_data()`, `get_node_data()`, and `delete_node_data()` let plugins persistently store data specific to nodes.
- **Message Handling**: Plugins can react to incoming messages from Meshtastic or Matrix by implementing specific methods.
- **Configuration Options**: Plugins can access configuration options like `channels` from the `config.yaml` file. Note that the `message_delay` is now configured globally under the `meshtastic` section.
- **Reactions**: `send_matrix_reaction(room_id, event_id, emoji)` — send emoji reactions to Matrix events for immediate visual feedback.
- **Command Parsing**: `get_matching_matrix_command_with_args(event)` — unified command matching and argument extraction in a single call. Returns `(command, args)` if matched, `None` otherwise.
- **Reply Threading**: `send_message()` supports `reply_id` for Meshtastic reply threading; `send_matrix_message()` supports `reply_to_event_id` for Matrix reply threading.

Each plugin must implement two key methods:

- `handle_meshtastic_message(packet, formatted_message, longname, meshnet_name)`
- `handle_room_message(room, event, full_message)`

These functions define how your plugin will handle incoming messages from Meshtastic nodes and Matrix rooms, respectively.

## Minimalist Plugin Example

Let's start with a simple example to get your feet wet. This plugin will respond to a specific command without handling channels or DMs, making it easier to understand the basics.

### Step 1: Set Up Your Plugin Repository

Plugins should be in their own project repositories. Create a new project repository on GitHub, GitLab, Codeberg, etc. Clone your new repo to your local machine and open it in your editor. Inside your cloned project, create a new file for the plugin.

_Note: For an easy start, you can fork this template repository [mmr-plugin-template](https://github.com/jeremiah-k/mmr-plugin-template) and add your own code._

For this example, create a file named `simple_responder.py` in your project repository.

### Step 2: Create the Plugin Class

Every plugin must inherit from `BasePlugin` and set its unique `plugin_name`. Here's the complete code for the `simple_responder` plugin:

```python
from mmrelay.plugins.base_plugin import BasePlugin
from mmrelay.matrix_utils import bot_command

class Plugin(BasePlugin):
    plugin_name = "simple_responder"

    async def handle_meshtastic_message(self, packet, formatted_message, longname, meshnet_name):
        if "decoded" in packet and "text" in packet["decoded"]:
            message = packet["decoded"]["text"].strip()

            if message == "!hello":
                # Send a response using the BasePlugin send_message method
                success = self.send_message(text="Hello from Meshtastic!", channel=0)
                if success:
                    return True  # Indicate that we handled the message
        return False  # Indicate that we did not handle the message

    async def handle_room_message(self, room, event, full_message):
        if bot_command("hello", event, require_mention=self.get_require_bot_mention()):
            # Use the send_matrix_message method from BasePlugin
            # This method handles client initialization and error checking automatically
            await self.send_matrix_message(room.room_id, "Hello from Matrix!", reply_to_event_id=event.event_id)
            return True  # Indicate that we handled the message
        return False  # Indicate that we did not handle the message
```

This example avoids complexities of channel and DM handling. It uses the `bot_command` function from `matrix_utils.py` to check if the message is a command directed at the bot, and the `send_message` method from `BasePlugin` to send a message to the mesh network.

Notice how simple this is - just define `plugin_name` as a class variable and implement the two required methods. The `BasePlugin` handles all the initialization automatically.

### Step 3: Activate the Plugin in Your Configuration

If your plugin is hosted in a repository and you want the relay to clone it automatically, specify the repository and use a commit pin:

> **Note**: `commit:` is recommended for production. `tag:` and `branch:` are mutable/moving and less safe.

```yaml
community-plugins:
  simple_responder:
    active: true
    repository: https://github.com/YourUsername/SimpleResponder.git
    commit: 0123456789abcdef0123456789abcdef01234567
    install_requirements: true # Optional; commit pins preferred
```

### Step 3.1: Keeping Community Plugin Code Fresh

For active community plugins, MMRelay syncs repositories at startup/reload using the configured ref:

- `commit`: remains pinned to the selected version and MMRelay can notify when upstream default-branch HEAD moves
- `tag`: remains pinned to the selected tag (tags can still be retargeted)
- `branch`: follows remote branch updates (moving target)

To avoid stale Python bytecode behavior after updates, MMRelay removes plugin `__pycache__` directories and `.pyc` files before loading plugin modules.

### Step 4: Adding Dependencies

If your plugin requires additional Python packages, you can include a `requirements.txt` file in your repository.

#### Community Plugin Dependency Installation

- **Default behavior**: Community plugin dependencies are not auto-installed.
- **Opt-in**: Set `install_requirements: true` on the plugin.
- **Ref behavior**: `commit` refs are preferred and allow dependency install.
- **Ref behavior**: Explicit `branch` and `tag` refs allow dependency install but log warnings.
- **Ref behavior**: Missing ref (implicit default branch) is not eligible for dependency install.
- **Install timing**: Dependencies install once per resolved local commit.
- **Install timing**: No reinstall when the checked-out commit is unchanged.

```text
# Example requirements.txt
gpxpy==1.5.0
requests==2.28.1
```

When dependency install is enabled for a plugin, MMRelay detects whether it runs under pip or pipx and uses the appropriate install method:

- For pip installations: `pip install -r requirements.txt`
- For pipx installations: `pipx inject mmrelay <package>` for each package

### Step 5: Running and Testing the Plugin

After adding the plugin to your configuration, restart the relay. You should see a line in your log indicating that the **simple_responder** plugin has started:

```bash
DEBUG:Plugin:simple_responder:Started with priority=10
```

You can then send messages via Meshtastic or Matrix to verify that the plugin is working as expected.

### Step 6: Publishing and Versioning

Once your plugin is working, create a versioned release so users can pin to a specific commit. This is the recommended workflow for sharing community plugins:

**1. Create a release** using the [GitHub CLI](https://cli.github.com/):

```bash
gh release create v1.0.0 --generate-notes
```

This creates the git tag and a GitHub Release in one step, with auto-generated release notes from your merged PRs and commits. You can edit the notes afterward on the release page. Add `--draft` to save without publishing, or `--prerelease` for pre-release versions.

If you don't have `gh` installed, you can create the tag manually:

```bash
git tag -a v1.0.0 -m "v1.0.0 - Initial release"
git push --tags
```

**2. Update your README** with the pinned commit hash so users can copy the config snippet directly:

```yaml
community-plugins:
  simple_responder:
    active: true
    repository: https://github.com/YourUsername/SimpleResponder.git
    commit: 0123456789abcdef0123456789abcdef01234567 # Pin to v1.0.0
```

**3. For future updates**, create a new release (`v1.1.0`, etc.) and update the commit hash in your README and release notes. Users update their config to the new hash to pick up changes.

## Creating a "Hello World" Plugin

Now, let's create a **HelloWorld** plugin. This plugin will simply log "Hello world" when it receives a message from either Meshtastic or Matrix, but won't send any responses.

Create a file named `hello_world.py` and add the following code:

```python
from mmrelay.plugins.base_plugin import BasePlugin

class Plugin(BasePlugin):
    plugin_name = "hello_world"

    async def handle_meshtastic_message(self, packet, formatted_message, longname, meshnet_name):
        self.logger.debug("Hello world, Meshtastic")
        return False  # Indicate that we did not handle the message

    async def handle_room_message(self, room, event, full_message):
        self.logger.debug("Hello world, Matrix")
        return False  # Indicate that we did not handle the message
```

Activate this plugin in your `config.yaml` just like you did with the `simple_responder` plugin.

## Useful Functions from Other Modules

Besides the methods in `BasePlugin`, there are several functions in the relay's codebase you can use to avoid reinventing the wheel:

- **Matrix Utilities**:
  - `bot_command(command, event, require_mention=False)`: A function from `matrix_utils.py` that helps determine if a Matrix message is a command directed at the bot. Core plugins use `require_mention=True` by default - use `self.get_require_bot_mention()` to respect configuration.
  - `send_matrix_message(room_id, message, formatted=True, reply_to_event_id=None)`: Use this method from `BasePlugin` to send Matrix messages. It handles client initialization and error checking automatically. Pass `reply_to_event_id` to send the message as a reply to a specific event.
  - `send_matrix_reaction(room_id, event_id, emoji)`: Send an emoji reaction to a Matrix event. Use this to provide immediate visual feedback (e.g. ✅ for success, ❌ for errors).
  - `get_matching_matrix_command_with_args(event)`: The preferred way to handle Matrix commands. Performs single-pass command matching and argument extraction. Returns `(command, args)` if a matching command is found, `None` otherwise. Handles bot mention detection, HTML normalization, and MXID pill support internally.

    **Example Usage**:

  ```python
  from mmrelay.matrix_utils import bot_command

  async def handle_room_message(self, room, event, full_message):
      if bot_command("status", event, require_mention=self.get_require_bot_mention()):
          # Handle the 'status' command using the BasePlugin method
          await self.send_matrix_message(room.room_id, "System is running smoothly.", reply_to_event_id=event.event_id)
          return True  # Indicate that we handled the message
      return False
  ```

  **Using `get_matching_matrix_command_with_args`** (preferred for new plugins):

  ```python
  async def handle_room_message(self, room, event, full_message):
      result = self.get_matching_matrix_command_with_args(event)
      if result is None:
          return False

      command, args = result
      await self.send_matrix_message(room.room_id, f"You said: {args}", reply_to_event_id=event.event_id)
      await self.send_matrix_reaction(room.room_id, event.event_id, "✅")
      return True
  ```

  **Sending Reactions**:

  ```python
  # Send a reaction to confirm command processing
  await self.send_matrix_reaction(room.room_id, event.event_id, "✅")

  # Send a reaction to indicate an error
  await self.send_matrix_reaction(room.room_id, event.event_id, "❌")
  ```

  > **Note**: Core plugins use `require_mention=True` by default. Use `self.get_require_bot_mention()` to respect the configured behavior.

- **Meshtastic Utilities**:
  - Use the `send_message(text, channel=0, destination_id=None, reply_id=None)` method from `BasePlugin` for sending Meshtastic messages. It handles connection management and queuing automatically. Pass `reply_id` to include a reply reference so clients render it as a reply to the original message.
  - Helper methods available: `is_direct_message(packet)` for DM detection and `get_my_node_id()` for accessing the relay's node ID.
  - For mesh command parsing, use `parse_mesh_bang_command(text, commands)` from `BasePlugin` to parse `!command` patterns consistently.
    - Default behavior matches only when `!command` is at the start of the message (ignoring leading spaces).
    - Set `allow_anywhere=True` only when you intentionally need backward-compatible embedded matching.
  - You can also call `connect_meshtastic()` directly when you need access to node data, device metrics, or other client information.

    **Example Usage**:

  ```python
  async def handle_meshtastic_message(self, packet, formatted_message, longname, meshnet_name):
      decoded = packet.get("decoded", {})
      text = decoded.get("text")
      parsed = self.parse_mesh_bang_command(text, ("status", "uptime"))
      if parsed is None:
          return False

      command, args = parsed
      # command is canonicalized to the value from the commands tuple
      await self.send_message(f"{command}: {args or 'ok'}", channel=packet.get("channel", 0))
      return True
  ```

- **Database Utilities**:
  - For storing plugin-specific data, use the data persistence methods provided by `BasePlugin`. If you need to access node information like long names or short names, you can use functions from `db_utils.py`.
    - `get_longname(meshtastic_id)`: Retrieve the longname for a given Meshtastic ID.
    - `get_shortname(meshtastic_id)`: Retrieve the shortname for a given Meshtastic ID.

  ```python
  from mmrelay.db_utils import get_longname, get_shortname

  longname = get_longname(sender_id)
  shortname = get_shortname(sender_id)
  ```

## Advanced Topics

As you get more comfortable with plugin development, you can explore advanced features to enhance your plugins.

### Handling Direct Messages (DMs) and Channel-Specific Responses

Plugins can respond differently to DMs and messages in specific channels. This is controlled by the `channels` setting in your plugin's configuration.

#### Responding Only to Direct Messages (DMs)

To make your plugin respond **only** to DMs and ignore all channel messages, set the `channels` list to be empty:

```yaml
plugins:
  my_plugin:
    active: true
    channels: [] # Empty list: plugin only responds to DMs
```

In your plugin, check whether to respond based on the channel and whether it's a DM using `is_channel_enabled`:

```python
if not self.is_channel_enabled(channel, is_direct_message=is_direct_message):
    self.logger.debug(f"Channel {channel} not enabled for plugin '{self.plugin_name}'")
    return False
```

#### Responding to All Mapped Channels

To make your plugin respond to all mapped channels (defined in `matrix_rooms`), either omit the `channels` setting or comment it out:

```yaml
plugins:
  my_plugin:
    active: true
    # channels: [0,1,3,4]  # Commented out or omitted; plugin responds to all mapped channels
```

By default, if `channels` is not specified, the plugin responds to all mapped channels. The `is_channel_enabled` method handles this logic internally.

#### Responding to Specific Channels

To make your plugin respond only to specific channels, list them in the `channels` setting:

```yaml
plugins:
  my_plugin:
    active: true
    channels: [0, 1, 3, 4] # List of Meshtastic channels to respond to
```

#### Handling Direct Messages (DMs)

By default, plugins always respond to DMs if active, regardless of `channels` configuration. The `is_channel_enabled` method in `BasePlugin` ensures DMs are always enabled:

```python
def is_channel_enabled(self, channel, is_direct_message=False):
    if is_direct_message:
        return True  # Always respond to DMs if the plugin is active
    else:
        return channel in self.channels
```

When processing a message, you can determine if it's a DM using either approach:

```python
    # Option 1: Use the BasePlugin helper method (recommended for simplicity)
    is_direct_message = self.is_direct_message(packet)

    # Option 2: Check manually if you need more control
    from mmrelay.meshtastic_utils import connect_meshtastic
    meshtastic_client = connect_meshtastic()
    toId = packet.get("to")
    myId = meshtastic_client.myInfo.my_node_num if meshtastic_client and meshtastic_client.myInfo else None
    is_direct_message = (toId == myId) if myId else False

    # Then use the result with channel checking
    if not self.is_channel_enabled(channel, is_direct_message=is_direct_message):
        return False
```

This ensures your plugin responds appropriately to DMs and channel messages based on your configuration.

### Using Data Persistence

MMRelay provides two main methods for plugins to store data:

1. **Database Storage**: For structured data that needs to be queried or updated frequently
2. **File System Storage**: For larger files, binary data, or data that needs to be accessed by external tools

#### Database Storage

`BasePlugin` provides easy-to-use methods for saving and retrieving plugin-specific data in the SQLite database:

```python
# Store data for a specific node (appends to existing data)
self.store_node_data(meshtastic_id, {"temperature": 25.5, "timestamp": "2024-01-01"})

# Replace all data for a specific node
self.set_node_data(meshtastic_id, [{"temperature": 25.5}])

# Get data for a specific node
node_data = self.get_node_data(meshtastic_id)  # Returns a list

# Get all data for this plugin across all nodes
all_data = self.get_data()

# Delete data for a specific node
self.delete_node_data(meshtastic_id)
```

This is ideal for storing telemetry data, user preferences, or tracking information that you need to query later.

#### File System Storage

For larger files or binary data, MMRelay provides a standardized directory structure at `~/.mmrelay/data/plugins/<plugin_name>/`. The `BasePlugin` class provides a method to get this directory:

```python
# Get the plugin's data directory (~/.mmrelay/data/plugins/my_plugin/)
data_dir = self.get_plugin_data_dir()

# Get a subdirectory (creates it if it doesn't exist)
images_dir = self.get_plugin_data_dir('images')
logs_dir = self.get_plugin_data_dir('logs')
```

##### Example: Storing Files

```python
import os
from mmrelay.plugins.base_plugin import BasePlugin

class Plugin(BasePlugin):
    plugin_name = "my_plugin"

    # No need to override __init__() unless you need custom initialization
    # BasePlugin handles initialization automatically

    def setup_data_directories(self):
        """Example method showing how to set up data directories when needed."""
        # Get the plugin's data directory
        self.data_dir = self.get_plugin_data_dir()

        # Or get a specific subdirectory
        self.images_dir = self.get_plugin_data_dir('images')

    def save_file(self, filename, content):
        file_path = os.path.join(self.data_dir, filename)
        with open(file_path, 'wb') as f:
            f.write(content)
```

##### Custom Data Directories

If your plugin needs to store data in a custom location (like a user-specified directory outside of `~/.mmrelay`), you can support this through configuration:

```python
# Check for custom directory in config
custom_dir = self.config.get('data_directory')
if custom_dir:
    # Expand user directory if needed (e.g., ~/my_data -> /home/user/my_data)
    custom_dir = os.path.expanduser(custom_dir)
    self.logger.info(f"Using custom data directory from config: {custom_dir}")
    self.data_dir = custom_dir
    # Ensure the directory exists
    os.makedirs(self.data_dir, exist_ok=True)
else:
    # Use the standardized plugin data directory
    self.data_dir = self.get_plugin_data_dir()
```

This allows users to specify their preferred data location in the plugin's configuration:

```yaml
plugins:
  my_plugin:
    active: true
    data_directory: ~/my_plugin_data
```

### Scheduling Background Tasks

If your plugin needs to perform periodic tasks, you can configure scheduled execution via your plugin's config. The `BasePlugin.start()` method reads the `schedule` block from plugin configuration and sets up recurring calls to your `background_job` method automatically. You do not need to override `start()` for basic scheduling.

Implement a `background_job` method in your plugin:

```python
def background_job(self):
    """Called on the configured schedule."""
    self.logger.info("Running periodic task")
```

Then configure the schedule interval in your plugin's config:

```yaml
plugins:
  my_plugin:
    active: true
    schedule:
      minutes: 5
```

Supported `schedule` keys: `seconds`, `minutes`, `hours`, and `at` (for time-of-day, combined with `hours` or `minutes`).

### Handling Meshtastic-Specific Commands

You can create specific commands for handling messages from the Meshtastic network. Here's a practical example that shows proper channel and DM handling with the message queue system:

```python
import asyncio

async def handle_meshtastic_message(self, packet, formatted_message, longname, meshnet_name):
    if "decoded" in packet and "text" in packet["decoded"]:
        message = packet["decoded"]["text"].strip()
        channel = packet.get("channel", 0)

        # Determine if the message is a direct message
        is_direct_message = self.is_direct_message(packet)

        # Check if this plugin should respond on this channel/DM
        if not self.is_channel_enabled(channel, is_direct_message=is_direct_message):
            return False

        if message.lower() == "!status":
            # Respect the response delay to avoid overwhelming the mesh
            await asyncio.sleep(self.get_response_delay())

            response = f"System status: OK. Nodes online: {len(meshtastic_client.nodes)}"
            fromId = packet.get("fromId")

            if is_direct_message:
                # Send DM response
                self.send_message(text=response, destination_id=fromId)
            else:
                # Send channel response
                self.send_message(text=response, channel=channel)

            return True  # We handled this message

    return False  # We didn't handle this message
```

**Note on Response Delay**: If your plugin automatically responds to mesh commands, respect the `message_delay` configuration option. It's set globally under `meshtastic` in `config.yaml`. Retrieve it using `self.get_response_delay()` and apply it before sending your response, as shown above. This helps manage network traffic and prevents overwhelming the mesh network.

> **Note**: The config key `plugin_response_delay` is deprecated. Use `message_delay` instead. If both are present, `message_delay` takes precedence. The minimum enforced delay is 2.0 seconds.

**Example `config.yaml` Setting:**

```yaml
meshtastic:
  message_delay: 5 # Delay in seconds before plugin responses; defaults to 2.5
```

## Appendix: `bot_command()` Implementation

The `bot_command` helper (in `matrix_utils.py`, implemented in `matrix/command_bridge.py`) determines whether an incoming Matrix message is a command for this bot. It accepts a `require_mention` flag:

```python
def bot_command(command: str, event, require_mention: bool = False) -> bool:
    full_message = (getattr(event, "body", "") or "").strip()
    if not command:
        return False
    content = event.source.get("content", {})
    formatted_body = content.get("formatted_body", "")

    # Remove HTML tags and extract the text content
    text_content = re.sub(r"<[^>]+>", "", formatted_body).strip()

    bodies = [full_message, text_content]

    bare_pattern = rf"^!{re.escape(command)}(?:\s|$)"

    if not require_mention and any(
        re.match(bare_pattern, body, re.IGNORECASE) for body in bodies if body
    ):
        return True

    mention_parts = []
    for ident in (bot_user_id, bot_user_name):
        if ident:
            mention_parts.append(re.escape(str(ident)))

    if not mention_parts:
        return False

    pattern = rf"^(?:{'|'.join(mention_parts)})[,:;]?\s*!{re.escape(command)}(?:\s|$)"

    return any(re.match(pattern, body, re.IGNORECASE) for body in bodies if body)
```

### Default Behavior

- **Core plugins**: `require_mention=True` by default (configurable via `require_bot_mention` setting)
- **Custom plugins**: `require_mention=False` by default

Use `self.get_require_bot_mention()` in your plugin to respect the configured behavior:

```python
async def handle_room_message(self, room, event, full_message):
    if bot_command("status", event, require_mention=self.get_require_bot_mention()):
        # Handle the command
        return True
    return False
```

- With `require_mention=False`, `!command` is enough.
- With `require_mention=True` (default for core plugins), only explicit mentions of **this** bot (MXID/display name) count—mentions of other users or bots will not trigger.

## Best Practices

1. **Use Logging Liberally**: Use `self.logger` to record key events, errors, or other relevant info for debugging and monitoring.
2. **Keep Plugins Modular**: Each plugin should handle a distinct piece of functionality for easier maintenance and debugging.
3. **Avoid Blocking Operations**: The relay is asynchronous, so be careful not to use blocking calls that could delay message handling.
4. **Respect Plugin Priorities**: Set plugin priorities appropriately by defining the `priority` attribute within your plugin class to control the order of message processing.
5. **Handle Response Delays**: If your plugin sends automatic responses, use `await asyncio.sleep(self.get_response_delay())` to respect the globally configured response delay. With the message queue system, this is less critical but still recommended.
6. **Manage Channel Responses**: Use `self.is_channel_enabled(channel, is_direct_message=is_direct_message)` to control where your plugin responds and ensure it handles DMs appropriately.
7. **Use BasePlugin Methods**: Use the `send_matrix_message()` method for Matrix messages and `send_message()` method for Meshtastic messages. These methods handle initialization, error checking, and queuing automatically.
8. **Leverage Existing Functions**: Utilize functions from `matrix_utils.py`, `meshtastic_utils.py`, and `db_utils.py` to simplify your plugin code and maintain consistency.
9. **Use Standardized Data Storage**: Store plugin data in the standardized locations:
   - For structured data: Use the database methods (`store_node_data()`, `get_node_data()`, etc.)
   - For files and binary data: Use `self.get_plugin_data_dir()` to get the plugin's data directory
10. **Helper Methods Available**: Use `is_direct_message(packet)` and `get_my_node_id()` for common patterns, or call `connect_meshtastic()` directly when you need access to node data or device metrics.
11. **Use Matrix Reactions**: Send ✅/❌ emoji reactions to provide immediate visual feedback to users. Core plugins use this pattern consistently:

    ```python
    try:
        # ... process command ...
        await self.send_matrix_reaction(room.room_id, event.event_id, "✅")
    except Exception:
        await self.send_matrix_reaction(room.room_id, event.event_id, "❌")
    ```

## Next Steps

Now that you know the basics, consider adding more complex features to your plugin. You could interact with external APIs, respond to specific commands, or handle more detailed data from the Meshtastic network. Check out existing plugins like `nodes_plugin.py` or `weather_plugin.py` for more ideas and examples.

If you have questions or run into issues, feel free to ask in the project's Matrix room [#mmrelay:matrix.org](https://matrix.to/#/#mmrelay:matrix.org).

Happy coding!
