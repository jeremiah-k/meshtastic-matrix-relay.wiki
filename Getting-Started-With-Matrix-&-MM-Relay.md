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
- **[Windows installer](https://github.com/jeremiah-k/meshtastic-matrix-relay/releases)**
- **[Docker](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/DOCKER.md)**
- **[Helm](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/HELM.md)**
- **[Kubernetes](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/KUBERNETES.md)**

### Windows installs and upgrades

The installer keeps writable data under `%LOCALAPPDATA%\mmrelay`, separate from the executable directory. Existing installer-directory homes and the historical `%LOCALAPPDATA%\mmrelay\mmrelay` location remain discoverable; installing an upgrade does not automatically move their data.

Applicable interactive upgrades show an unchecked **Review and migrate existing MMRelay data** option on the Finish page. Selecting it opens the preview-and-confirm flow before any selected relay launch. Fresh installs, migrated homes, explicit overrides, occupied destinations, and silent installs do not get the offer. Applicable homes also receive one startup reminder until relocated.

To relocate an existing home, stop MMRelay and choose **MM Relay Migrate Data** from the Start menu. The shortcut previews the selected source and destination and asks for confirmation. It refuses occupied destinations and explicit home overrides, and saves a source snapshot before moving credentials, database contents, and plugin state. Keep an independent backup and verify the relay before removing migration backups. See the [Windows migration guide](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/MIGRATION_1.3.md#windows-specific-notes).

Successful migration also archives redundant legacy SQLite databases and their sidecars under the active home's `.migration_backups/legacy-databases-*` directory, verifies every copy, and removes those files from the legacy directories. The active database and unrelated files are preserved. Retain the backups until the relay has been verified.

The **MM Relay Config** shortcut follows the active data home before and after migration. Installer-generated configuration requires a full Matrix user ID, such as `@relay:example.org`, rather than only the account's local username. Windows supports Matrix E2EE through the `mmrelay[e2e]` extra (vodozemac backend, Python 3.11-3.14).

**MM Relay Setup Authentication** retains password login. **MM Relay OAuth Login** starts experimental native OAuth: enter the homeserver, open the displayed HTTPS address on a trusted device, approve the displayed code, and keep the command window open until credentials are saved. OAuth works independently of E2EE on Windows; for encrypted rooms, install the `mmrelay[e2e]` extra as described in the E2EE guide. Existing credentials are not replaced automatically. See the [OAuth guide](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/MATRIX_OAUTH.md) for requirements and session changes. Upgrades remove the historical **Setup Authentication** shortcut alias in the selected Start-menu group.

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
