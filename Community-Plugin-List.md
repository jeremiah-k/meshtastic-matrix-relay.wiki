Community plugins are maintained in separate repositories and loaded into the MMRelay process. Follow each project's instructions and check compatibility with your installed MMRelay version. A listing here describes its purpose rather than certifying a particular revision.

## Available plugins

| Project                                                             | Purpose                                                                            |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [GPX Tracker](https://github.com/fernandodpr/MMR-GPXTRacker)        | Record received node positions as per-device GPX tracks organized by date.         |
| [DM Receiver Basic](https://github.com/jeremiah-k/mmr-dm-rcv-basic) | Forward direct messages addressed to the relay node into a configured Matrix room. |
| [Varsom](https://gitlab.com/heigre/varsom-plugin)                   | Respond to requests for Norwegian avalanche forecasts.                             |

## Install and update

Use the community-plugins section of config.yaml with the repository URL, active: true, and a real commit pin. The configuration key should match the plugin's plugin_name. Required dependencies are not installed automatically unless install_requirements is enabled for a trusted plugin with an eligible explicit ref.

Repository examples may target an older loader or data layout. Use the [Plugin Development Guide](Plugin-Development-Guide#installation-and-configuration) for the MMRelay installation contract, including ref precedence, dependency installation, custom-plugin alternatives, and storage helpers.

## Contribute a listing

Provide a repository link, a short description, installation instructions, supported MMRelay versions, and a release or commit users can pin. The [Plugin Development Guide](Plugin-Development-Guide) explains the API and verification expectations.
