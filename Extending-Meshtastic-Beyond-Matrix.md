MMRelay connects a Meshtastic channel to a Matrix room. A separate Matrix bridge can connect that room to another platform, allowing messages to travel through Matrix between the platform and the mesh. Matrix maintains a [bridge directory](https://matrix.org/ecosystem/bridges/) with projects for services such as Discord, Telegram, and SMS.

MMRelay does not install or manage those bridges. Follow the selected bridge's own deployment instructions and check its support for the platform, room type, and encryption settings you intend to use.

## Message flow

```text
Meshtastic channel ↔ MMRelay ↔ Matrix room ↔ platform bridge ↔ other platform
```

The ordinary [MMRelay mapping and relay rules](How-MMRelay-Works) apply. Messages entering Matrix from another platform are eligible for forwarding to the mesh only when the room is mapped and mesh broadcasting is enabled. Text sent to the mesh is subject to Meshtastic's payload limits.

Formatting, replies, reactions, attachments, and sender identities may be represented differently by each bridge. Do not assume that an external bridge preserves MMRelay's Meshtastic metadata or that every feature survives the round trip. Plugin commands also need to satisfy the configured Matrix mention and command rules.

## Before connecting a room

- Test ordinary messages in both directions, then test replies and reactions separately.
- Confirm that room membership and the external platform's audience match the traffic intended for the mesh.
- Check for duplicate messages and loops, especially when more than one relay or bridge connects the same communities.
- Verify encryption support along the complete route. Matrix E2EE does not make a message remain encrypted after a bridge delivers it to a different platform or a Meshtastic channel.

See [Core Plugins](Core-Plugins) for plugin behavior and the [E2EE Guide](https://github.com/jeremiah-k/meshtastic-matrix-relay/blob/main/docs/E2EE.md) for MMRelay's Matrix encryption setup.
