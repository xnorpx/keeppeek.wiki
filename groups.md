# Groups and two-way audio: current status

**Live participant groups are not operational in the current KeepPeek server and browser runtime.** KeepPeek uses "group" in three distinct places and separates planned participant groups from shipped camera talkback.

## Current status

| Surface / layer                             | Current state                                                                                                   |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Settings** (`/settings`)                  | No live participant group controls exist in `/settings`.                                                        |
| Protobuf wire contract (`api/webrtc.proto`) | Reserves legacy `GroupCommand` tags with no active group command, capability, or state messages.                |
| Running server & browser runtime            | Does **not** handle participant groups. No group names, participant counts, join sessions, or recordings exist. |
| `config.toml`                               | No `[groups]` section exists. Do not invent one or infer runtime support from generated types.                  |

See the [configuration reference](https://github.com/xnorpx/keeppeek/wiki/configuration-reference) for all supported `config.toml` sections.

## Three different uses of grouping

| Concept                               | Shipped today | Purpose                                                                             | What it does **not** grant                                     |
| ------------------------------------- | :-----------: | ----------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Camera group labels and access grants |      Yes      | Organize cameras with TOML namespaces (such as `outdoor`) and scope **User** access | Membership in any voice, walkie-talkie, or conference session  |
| Saved dashboards and their audience   |      Yes      | Share a live-wall layout (`peek_layouts`) with selected viewers                     | Access to cameras outside the viewer's own camera grants       |
| Live participant groups               |      No       | Planned named camera collections with optional live participant audio/video fanout  | Any working walkie-talkie, conference, or group admin UI today |

Use [Authentication and access control](https://github.com/xnorpx/keeppeek/wiki/authentication#camera-and-dashboard-access) for camera group grants and [Live wall](https://github.com/xnorpx/keeppeek/wiki/live-wall) for saved dashboards. Both work independently of live participant groups.

## Camera talkback vs live participant groups

Support for camera talkback does not imply support for live participant groups:

| Feature                 | Direction & target                                      | Shipped today | Where to configure / read more          |
| ----------------------- | ------------------------------------------------------- | :-----------: | --------------------------------------- |
| Browser **Talk**        | Administrator microphone → physical camera speaker      |      Yes      | [Camera controls](https://github.com/xnorpx/keeppeek/wiki/camera-controls) |
| **Broadcast talkback**  | Administrator microphone → all or camera-group speakers |      Yes      | [Camera controls](https://github.com/xnorpx/keeppeek/wiki/camera-controls) |
| Live participant groups | Browser/client ↔ client media fanout via KeepPeek       |      No       | Planned design only (see below)         |

## Planned group design contract

See [group client scenarios (`docs/groups.md`)](https://github.com/xnorpx/keeppeek/wiki/Engineering-groups) for the planned protocol design covering server-owned group definitions, full-duplex media without floor control, and per-participant virtual sources. That document defines intended future behavior only and does not represent shipped runtime support.
