# KeepPeek

**Local-first Rust NVR and WebRTC media gateway for IP cameras.** Custom native Reolink protocol, built-in Apple HomeKit on any OS, and a built-in MCP server for easy camera setup.

KeepPeek writes camera-native H.264 and H.265 streams directly to standard fragmented MP4 files with zero video transcoding. Watch multi-camera live walls in your browser over WebRTC, search events, and connect cameras to Home Assistant and Apple HomeKit. Run KeepPeek natively on Linux, macOS, and Windows with unlimited cameras and zero cloud lock-in.

Visit [keeppeek.app](https://keeppeek.app) or join the [KeepPeek Discord](https://discord.gg/sNxh3qJweK) for setup help, camera brands, MCP debugging, and development chat.

> **Pre-1.0.0:** KeepPeek is pre-`1.0.0`, so the API and configuration can introduce breaking changes in minor releases. See [Release readiness and known limitations](https://github.com/xnorpx/keeppeek/wiki/release-readiness) before relying on a build.

## Try KeepPeek in 60 seconds

Start the multi-arch container (`linux/amd64`, `linux/arm64`) and add two free public H.264 demo cameras with no local hardware:

```sh
mkdir -p keeppeek-data
sudo chown 65532:65532 keeppeek-data
docker run --rm --name keeppeek -p 8081:8081 \
  -v "$(pwd)/keeppeek-data:/config" \
  ghcr.io/xnorpx/keeppeek:latest
```

1. Open `http://localhost:8081` and complete `/setup`.
2. Open **Cameras → Add camera** (`/cameras/new`) and select **Add 2 free demo cameras**.
3. Open **Dashboard** (`/`) to watch the live multi-camera WebRTC wall.

See [Get started](https://github.com/xnorpx/keeppeek/wiki/get-started) for native macOS `.dmg`, signed Windows installers, Linux archives, and browser H.265 setup.

## Easy setup with the built-in MCP server

KeepPeek ships a human-gated **MCP server** (`keeppeek mcp` and opt-in `POST /mcp`) plus bundled MIT-licensed agent skills. Connect **Claude, Codex, Cursor, or Gemini** to discover LAN cameras, test streams, configure storage and integrations, and inspect live health:

```sh
keeppeek mcp skill --output ./skills/keeppeek-mcp
```

- **No passwords in chat:** Collect camera secrets out-of-band over a single-use loopback page (`/mcp/secret-entry`) or `keeppeek secret` and store `{secret:KEY}` references.
- **Audited diff previews:** Agents stage redacted plans (`plan_configuration_change`) for human approval before changes apply.
- **Safe defaults:** MCP network access, configuration writes, and camera hardware writes all default to off.

See [MCP server and LLM configuration](https://github.com/xnorpx/keeppeek/wiki/mcp) for the full walkthrough and multi-client plugin install.

## Custom Reolink protocol and built-in Apple HomeKit

- **Custom Reolink Baichuan protocol (`reo-proto`):** KeepPeek speaks Reolink's binary Baichuan protocol over TCP and UDP directly instead of relying on RTSP/RTP fragmentation. Ingest complete frames, native AI alarms (`person`, `vehicle`, `animal`, `package`, `doorbell_press`), PTZ, verified-speaker browser **Talk**, and local FTP/SMTP push clips from battery and solar cameras.
- **Built-in pure-Rust Apple HomeKit (HAP):** Export cameras straight to Apple Home from Linux, Docker (`--network host`), macOS, or Windows with zero FFmpeg and no separate bridge. KeepPeek handles HAP, multi-NIC mDNS, SRTP, H.264 passthrough, and pure-Rust Opus audio in-process. Reveal the 60-second QR code and scan it in Apple Home ([HomeKit setup](https://github.com/xnorpx/keeppeek/wiki/homekit)).

## Product tour

Watch the full KeepPeek tour covering live walls, public RTSP demos, 8x digital zoom, Events search, and guest review links. It also covers Home Assistant, pure-Rust Apple HomeKit, external AI over the MIT-licensed API, and MCP. See [Demo videos](https://github.com/xnorpx/keeppeek/wiki/demo-videos) for all narrated walkthroughs.

[![Watch: KeepPeek product tour video](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/overview.desktop.keeppeek-tour.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/overview.desktop.keeppeek-tour.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/overview.desktop.keeppeek-tour.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/overview.desktop.keeppeek-tour.vtt)

## At a glance

| Area                   | Typical cloud or legacy NVR                       | KeepPeek                                                                          |
| ---------------------- | ------------------------------------------------- | --------------------------------------------------------------------------------- |
| **Camera setup**       | Manual RTSP URL hunting and YAML edits            | Guided wizard, 60s demo cameras, and built-in MCP server (no secrets in chat)     |
| **Reolink cameras**    | RTSP/ONVIF workarounds and missing AI alarms      | Custom Rust Baichuan protocol (TCP/UDP), native AI events, PTZ, and browser Talk  |
| **Apple HomeKit**      | Separate bridge container, FFmpeg, or cloud relay | Built-in pure-Rust HAP, mDNS, SRTP, and Opus on Linux, Docker, macOS, and Windows |
| **Home Assistant**     | Proxied streams through the hub                   | Direct browser-to-KeepPeek WebRTC card (`custom:keeppeek-card`) via HACS          |
| **Recording format**   | Proprietary container or CPU re-encoding          | Camera-native H.264/H.265 in standard fragmented MP4                              |
| **Viewer client**      | Dedicated desktop app or vendor portal            | Embedded Svelte 5 web UI in your browser                                          |
| **Object detection**   | Forced bundled models or paid cloud tiers         | Camera-native AI events plus optional external AI over MIT API                    |
| **Limits and pricing** | Per-camera fees or subscriptions                  | Unlimited cameras, `AGPL-3.0-only` server, `MIT` public API                       |

## Application screenshots

Explore KeepPeek's core screens:

|                                                                                                                                     |                                                                                                                                     |                                                                                                                                        |
| :---------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------: |
|        ![Multi-camera live wall in dark theme](https://raw.githubusercontent.com/wiki/xnorpx/keeppeek/assets/book/src/images/screens/01-live-wall-dark.png)<br>[Live Wall (Dark)](https://github.com/xnorpx/keeppeek/wiki/live-wall)        |       ![Multi-camera live wall in light theme](https://raw.githubusercontent.com/wiki/xnorpx/keeppeek/assets/book/src/images/screens/02-live-wall-light.png)<br>[Light Theme Wall](https://github.com/xnorpx/keeppeek/wiki/live-wall)       |     ![Focused viewer with digital zoom](https://raw.githubusercontent.com/wiki/xnorpx/keeppeek/assets/book/src/images/screens/03-viewer-digital-zoom.png)<br>[Viewer & Digital Zoom](https://github.com/xnorpx/keeppeek/wiki/digital-zoom)     |
| ![Keep UTC timeline and coverage](https://raw.githubusercontent.com/wiki/xnorpx/keeppeek/assets/book/src/images/screens/04-keep-timeline-export.png)<br>[Keep UTC Timeline](https://github.com/xnorpx/keeppeek/wiki/recording-and-evidence) | ![Events search and detail drawer](https://raw.githubusercontent.com/wiki/xnorpx/keeppeek/assets/book/src/images/screens/05-events-detail-activity.png)<br>[Events & Activity](https://github.com/xnorpx/keeppeek/wiki/events-and-activity) |     ![Add camera wizard with catalog](https://raw.githubusercontent.com/wiki/xnorpx/keeppeek/assets/book/src/images/screens/06-camera-wizard-catalog.png)<br>[Add Camera Wizard](https://github.com/xnorpx/keeppeek/wiki/camera-controls)      |
|        ![Camera details and PTZ controls](https://raw.githubusercontent.com/wiki/xnorpx/keeppeek/assets/book/src/images/screens/07-camera-controls-ptz.png)<br>[PTZ & Talk](https://github.com/xnorpx/keeppeek/wiki/camera-controls)        |        ![System health and diagnosis](https://raw.githubusercontent.com/wiki/xnorpx/keeppeek/assets/book/src/images/screens/08-system-health-diagnosis.png)<br>[Fleet Health](https://github.com/xnorpx/keeppeek/wiki/camera-health)        | ![Home Assistant Lovelace card](https://raw.githubusercontent.com/wiki/xnorpx/keeppeek/assets/book/src/images/screens/09-home-assistant-and-integrations.png)<br>[Home Assistant Card](https://github.com/xnorpx/keeppeek/wiki/home-assistant) |

## Core capabilities

| Area                             | What KeepPeek provides                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Camera ingest and controls**   | Connect Reolink (`reo-proto` Baichuan TCP/UDP), Dahua/EmpireTech (ONVIF/RTSP and HTTP CGI), TP-Link Tapo (RTSP/ONVIF, Legacy HTTPS/KLAP, TCP `8800`, and H100/H200 hubs), and Hikvision/Annke (SADP/ISAPI). Connect generic ONVIF/RTSP (Retina), battery push ingest (FTP/SMTP), manual RTSP, or 1-click **Free public demo cameras**. Operate advertised PTZ and Administrator browser **Talk** on supported speakers. |
| **Zero-re-encode MP4 recording** | Write camera-native H.264/H.265 video and supported audio directly to fragmented ISO MP4 segments across named storage volumes and an optional local archive. Play finalized MP4 files directly in VLC or `ffprobe` without KeepPeek installed.                                                                                                                                                                         |
| **Live and recorded WebRTC**     | Serve multi-camera live walls, kiosk display, focused single-camera viewing, and UTC day timelines over WebRTC. Support exact frame stepping, synchronized multi-camera comparison, bounded timelapse review, MP4 clip exports, and isolated `/share` guest links.                                                                                                                                                      |
| **Events and analytics**         | Store camera-native events (Reolink, Hikvision/Annke ISAPI, Dahua/EmpireTech HTTP CGI, TP-Link Tapo, ONVIF PullPoint, and RTSP metadata), battery push media, and external WebRTC AI detections. Search with boolean expressions and hybrid semantic ranking (`/events`). Inspect bounded temporal summaries on `/activity`.                                                                                            |
| **Alerts and integrations**      | Evaluate server-owned notification rules for browser alerts, Pushover, webhooks, and opt-in Keeppeek Service mobile push signaling. Forward normalized metadata over MQTT 5 and expose Prometheus `GET /metrics`. Export cameras to **Apple HomeKit** (pure-Rust HAP/Opus, no FFmpeg), embed the direct **Home Assistant** WebRTC card, and connect AI assistants over **MCP**.                                         |
| **Operations and health**        | Track camera, stream, storage, and server health in the web UI, foreground terminal dashboard (`--tui auto`), and Prometheus metrics. Manage durable state in `config.toml` and `secrets.toml` with ZIP export/apply, crash-safe restore, supervised upgrades, and recording maintenance.                                                                                                                               |

## Architecture and development principles

- **Browser-decoded video, pure-Rust audio:** KeepPeek runs a native Rust server without bundling video codecs or a desktop browser runtime. The Svelte 5 web UI uses your browser and OS media stack to decode video. Use **Google Chrome** with H.265 hardware decoding enabled for H.265 cameras ([browser setup](https://github.com/xnorpx/keeppeek/wiki/get-started#browser-requirements-and-h265-hevc-playback)). Real-time AAC-LC and G.711 audio transcodes to Opus in pure Rust without FFmpeg.
- **Modular external AI:** Recording and playback never depend on object detection, external AI services, or transcoders. Optional detectors and bridges connect through the MIT-licensed API while recording continues with zero dropped frames if an external service stops.
- **Human-directed, AI-assisted engineering:** KeepPeek uses AI tools for implementation, testing, documentation, and review. People remain accountable for architecture, security, and release decisions.

## Book map

| Section                          | Chapter                                                                 | Use it for                                                                                                                              |
| -------------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Overview**                     | [Feature guide and navigation](https://github.com/xnorpx/keeppeek/wiki/feature-guide)                      | Map every route, Settings section, workflow, and unavailable control to its owning page.                                                |
| **Getting started**              | [Get started](https://github.com/xnorpx/keeppeek/wiki/get-started)                                         | Install on Linux/Docker, macOS, or Windows, configure browser H.265, complete `/setup`, try Free public demo cameras, and add a camera. |
|                                  | [Authentication and access control](https://github.com/xnorpx/keeppeek/wiki/authentication)                | Configure local trust, named credentials, OIDC, roles, camera grants, reverse proxies, and session revocation.                          |
|                                  | [Demo videos](https://github.com/xnorpx/keeppeek/wiki/demo-videos)                                         | Watch walkthroughs of KeepPeek's core workflows.                                                                                        |
| **Cameras**                      | [Camera controls](https://github.com/xnorpx/keeppeek/wiki/camera-controls)                                 | Run discovery, catalog matching, Free public demo cameras, stream tests, PTZ, browser **Talk**, and profiles.                           |
|                                  | [TP-Link Tapo cameras](https://github.com/xnorpx/keeppeek/wiki/tapo)                                       | Configure Tapo Camera Account RTSP/ONVIF, optional HTTPS/KLAP/8800 control, hub children, and TLS leaf pinning.                         |
|                                  | [Battery cameras and push ingest](https://github.com/xnorpx/keeppeek/wiki/battery-cameras-and-push-ingest) | Configure sleeping battery/solar cameras with local FTP/SMTP push ingest, `sleep_when_idle`, and firewall rules.                        |
|                                  | [Camera and stream health](https://github.com/xnorpx/keeppeek/wiki/camera-health)                          | Diagnose camera, stream, storage, and recorder states via web UI, TUI, and Prometheus `/metrics`.                                       |
| **Watching & investigating**     | [Live wall and kiosk display](https://github.com/xnorpx/keeppeek/wiki/live-wall)                           | Manage saved dashboards, layout editing, audience sharing, kiosk wake lock, and browser decode limits.                                  |
|                                  | [Recording and evidence](https://github.com/xnorpx/keeppeek/wiki/recording-and-evidence)                   | Investigate UTC timelines, exact frame stepping, synchronized review, timelapse, bookmarks, exports, and archive.                       |
|                                  | [Events and activity analytics](https://github.com/xnorpx/keeppeek/wiki/events-and-activity)               | Search events with boolean/semantic queries, triage reviews and bookmarks, and inspect `/activity` trends.                              |
|                                  | [Guest review links](https://github.com/xnorpx/keeppeek/wiki/guest-review)                                 | Issue, scope, open, and revoke time-bounded external clip review links (`/share`).                                                      |
|                                  | [Digital zoom and pan](https://github.com/xnorpx/keeppeek/wiki/digital-zoom)                               | Use browser-side digital zoom and pan without moving physical PTZ hardware.                                                             |
| **Events & integrations**        | [Native camera events](https://github.com/xnorpx/keeppeek/wiki/native-camera-events)                       | Configure Reolink, Hikvision/Annke ISAPI, Dahua/EmpireTech CGI, TP-Link Tapo, ONVIF PullPoint, and RTSP metadata.                       |
|                                  | [External analysis](https://github.com/xnorpx/keeppeek/wiki/external-analysis)                             | Subscribe to WebRTC media and publish normalized detections from an external Python or custom AI service.                               |
|                                  | [Notifications and integrations](https://github.com/xnorpx/keeppeek/wiki/notifications-and-integrations)   | Configure rules, Pushover, webhooks, Keeppeek Service push signaling, and MQTT 5 forwarding.                                            |
|                                  | [Home Assistant card](https://github.com/xnorpx/keeppeek/wiki/home-assistant)                              | Embed direct browser WebRTC camera views in Home Assistant dashboards.                                                                  |
|                                  | [Apple HomeKit camera export](https://github.com/xnorpx/keeppeek/wiki/homekit)                             | Export cameras directly to Apple Home over local pure-Rust HAP/SRTP and Opus with zero FFmpeg or cloud relay.                           |
|                                  | [MCP server and LLM configuration](https://github.com/xnorpx/keeppeek/wiki/mcp)                            | Connect AI assistants via `keeppeek mcp` stdio bridge or opt-in `POST /mcp` with explicit write approval.                               |
|                                  | [Groups and two-way audio: current status](https://github.com/xnorpx/keeppeek/wiki/groups)                 | Distinguish camera access labels, dashboard audiences, shipped **Talk**, and unavailable live groups.                                   |
| **Administration & recovery**    | [Visual configuration management](https://github.com/xnorpx/keeppeek/wiki/configuration-management)        | Edit settings safely in `/settings`, distinguish save vs. apply vs. restart, and manage templates/profiles.                             |
|                                  | [Configuration reference](https://github.com/xnorpx/keeppeek/wiki/configuration-reference)                 | Look up every `config.toml` section, field, default, bound, ownership rule, and `{secret:KEY}` pattern.                                 |
|                                  | [Backup and restore](https://github.com/xnorpx/keeppeek/wiki/backup-and-restore)                           | Understand backup lifecycles, restart durability, crash-safe staged activation, rollback, and private-file rules.                       |
|                                  | [Export and import configuration](https://github.com/xnorpx/keeppeek/wiki/configuration-export-import)     | Export and apply two-file format-3 configuration ZIP bundles through Settings, `keeppeek config` CLI, or HTTP.                          |
|                                  | [Upgrades and migrations](https://github.com/xnorpx/keeppeek/wiki/upgrades-and-migrations)                 | Run manual or `keeppeek-supervisor` upgrades, rollbacks, startup migrations, and deliberate storage relocation.                         |
|                                  | [Automatic updates and security](https://github.com/xnorpx/keeppeek/wiki/automatic-updates-and-security)   | Configure supervised update policies (`manual`, `notify`, `auto`), Ed25519 Manifest v2 verification, and security trade-offs.           |
|                                  | [Storage, buffering, and disk tradeoffs](https://github.com/xnorpx/keeppeek/wiki/storage)                  | Compare buffering profiles, GOP batching, RAM vs. disk-write tradeoffs, and global memory caps.                                         |
|                                  | [Recording maintenance](https://github.com/xnorpx/keeppeek/wiki/recording-maintenance)                     | Inspect integrity (`/recordings`), run scoped deletions and reconciliation, and manage local archive retention.                         |
|                                  | [Recording archive recovery](https://github.com/xnorpx/keeppeek/wiki/recording-archive-recovery)           | Recover offline or incomplete recording archives, catalogs, state stores, HomeKit pairings, and guest share grants.                     |
| **Understanding & contributing** | [How KeepPeek works](https://github.com/xnorpx/keeppeek/wiki/how-it-works)                                 | Trace runtime media/event paths, persistence boundaries, HTTP/WebRTC surfaces, and code entry points.                                   |
|                                  | [Users and design choices](https://github.com/xnorpx/keeppeek/wiki/users-and-design-choices)               | Review target users, brand/protocol support policy, architecture trade-offs, and product non-goals.                                     |
|                                  | [Release readiness and known limitations](https://github.com/xnorpx/keeppeek/wiki/release-readiness)       | Review pre-1.0.0 qualification criteria, supply-chain policy, soak tests, and known limitations.                                        |
|                                  | [Reporting bugs](https://github.com/xnorpx/keeppeek/wiki/reporting-bugs)                                   | Capture logs (`/settings/logs`), diagnostics packages, bug-reporting grants, usage reporting, and issue evidence.                       |
|                                  | [Open source and licensing](https://github.com/xnorpx/keeppeek/wiki/open-source-and-licensing)             | Review third-party credits and the AGPL server vs. MIT API and skills licensing split.                                                  |
|                                  | [Contributing](https://github.com/xnorpx/keeppeek/wiki/contributing)                                       | Follow repository tests, API contract rules, tooling policies, and pull request workflow.                                               |
