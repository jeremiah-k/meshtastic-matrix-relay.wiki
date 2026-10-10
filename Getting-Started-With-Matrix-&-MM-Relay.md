MMRelay normally uses two
Matrix accounts:

- a **dedicated bot account** used by the MMRelay service; and
- your **personal Matrix account** used in your normal Matrix client.

Before installing anything, read [How MMRelay Works](How-MMRelay-Works) for the
bridge model, room/channel mapping, and identity boundary.

## 1. Set up your personal Matrix account

1. Install a Matrix client such as [Element](https://element.io/download).
2. Create or sign in to your personal Matrix account.
3. You can use matrix.org or another homeserver that meets your needs.
4. Join [#mmrelay:matrix.org](https://matrix.to/#/#mmrelay:matrix.org) if you want project help or community discussion.

## 2. Prepare the MMRelay bot account

Create a separate Matrix account for the relay bot. The bot account is the
actual Matrix sender for traffic relayed from Meshtastic, so keeping it separate
from your personal account makes the bridge identity clear and easier to
operate.

The installation/authentication workflow will use this account when you run
`mmrelay auth login` or provide supported container credentials.

## 3. Install MMRelay

Choose the deployment method that fits the host connected to your Meshtastic
node:

- **[pip/pipx installation](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/INSTRUCTIONS.md)**
- **[Docker](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/DOCKER.md)**
- **[Helm](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/HELM.md)**
- **[Kubernetes](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/KUBERNETES.md)**

## 4. Configure the bridge

Your configuration tells MMRelay:

- how to connect to its Meshtastic node (`serial`, `ble`, or `tcp`/network);
- which Matrix bot account/homeserver to use; and
- which Matrix rooms map to which Meshtastic channels.

Start with the [Installation Guide](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/INSTRUCTIONS.md), then use the [Advanced Configuration Guide](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/ADVANCED_CONFIGURATION.md) only when you need the additional controls.

For encrypted Matrix rooms, also read the [E2EE Guide](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/E2EE.md).

## 5. Try a plugin command

Enable the desired plugin in the existing plugins section and restart the relay. For example, enable nodes and mention the bot with `!nodes` in a mapped room. Core commands require a bot mention by default unless configuration overrides it.

See [Core Plugins](Core-Plugins) for the command index and [Nodes Plugin](Nodes-Plugin) for field selection, filters, sorting, and limits.
