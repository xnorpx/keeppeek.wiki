# Demo videos

Audio-paced 1080p H.264/AAC product movies and chapter walkthroughs covering KeepPeek's real-server
workflows and interactive browser controls. Every video uses natural spoken narration, phrase-wrapped
English WebVTT captions, and a crisp poster frame, and is embedded directly in its matching book
chapter.

These are recorded demonstrations, not a live preview of the current build. Check the
[published manifest](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/manifest.json)
for the source commit, generation timestamp, content hashes, poster URLs, and scenario metadata for
every asset.

## Flagship marketing movies

Start with KeepPeek's three flagship end-to-end showcases before diving into individual chapter
walkthroughs:

### KeepPeek — Own Your Cameras

Watch the full KeepPeek product pitch and real-speed tour: zero-transcode MP4 recording in Rust, a
9-camera shared WebRTC live wall, 1-click free public demo cameras, instant Viewer with `8.0x`
browser-side digital zoom, Keep UTC timeline scrubbing with exact frame stepping and `SHA-256`
exports, isolated `/share` guest links, Home Assistant, pure-Rust Apple HomeKit, external AI over
the MIT-licensed public API, and MCP.

[![Watch: KeepPeek product tour movie](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/overview.desktop.keeppeek-tour.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/overview.desktop.keeppeek-tour.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/overview.desktop.keeppeek-tour.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/overview.desktop.keeppeek-tour.vtt)

### Try KeepPeek in 60 Seconds: Public RTSP Streams & Camera Wizard

Go from an empty KeepPeek server to a live multi-camera WebRTC wall in under a minute with zero
local hardware. Tour LAN subnet discovery, the embedded CCTV Database catalog, and manual RTSP
keyframe verification in `/cameras/new`, then add verified global H.264 streams from **Free public
demo cameras** (`Strbske Pleso`, `UC San Diego`, `Western Cape`, `Vaison-La-Romaine`, and `Wowza
Demo`) and inspect live WebRTC stream telemetry on the Dashboard.

[![Watch: public RTSP streams and camera wizard movie](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.public-demo-wizard.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.public-demo-wizard.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.public-demo-wizard.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.public-demo-wizard.vtt)

### Plug In Your Own AI: Simple Python Detection Service & WebRTC PTZ

See KeepPeek's modular AI architecture live: launch the simple Python reference example
(`examples/object_detection_service/`, `AGPL-3.0-only` reference example code — not a production
detector; Ultralytics YOLO carries its own upstream `AGPL-3.0` / `Enterprise` license, while
KeepPeek's public API under `api/` is `MIT`-licensed) to subscribe to encoded sub-stream video over
WebRTC, publish bounding-box `person` and `vehicle` detections, emit bounded `ptz_mimic` pulses,
jump from `/events` straight into `/keep` at the exact UTC moment, and stop the detector with
`Ctrl+C` while KeepPeek recording never drops a frame (`+0 ms` recording impact).

[![Watch: Python external AI detection and WebRTC PTZ movie](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/events.desktop.python-ai-detection.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/events.desktop.python-ai-detection.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/events.desktop.python-ai-detection.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/events.desktop.python-ai-detection.vtt)

## Video index

| Video                                                                                                                                 | Chapter                                                                                               | Recorder                  | Asset ID                               |
| ------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------- | -------------------------------------- |
| [KeepPeek — Own Your Cameras](https://github.com/xnorpx/keeppeek/wiki/demo-videos#keeppeek--own-your-cameras)                                                                            | [Introduction](https://github.com/xnorpx/keeppeek/wiki/introduction)                                                                     | Multi-scene flagship      | `overview.desktop.keeppeek-tour`       |
| [Try KeepPeek in 60 Seconds: Public RTSP Streams & Camera Wizard](https://github.com/xnorpx/keeppeek/wiki/demo-videos#try-keeppeek-in-60-seconds-public-rtsp-streams--camera-wizard)     | [Get started](https://github.com/xnorpx/keeppeek/wiki/get-started), [Camera controls](https://github.com/xnorpx/keeppeek/wiki/camera-controls)                              | Real server + public RTSP | `cameras.desktop.public-demo-wizard`   |
| [Plug In Your Own AI: Simple Python Detection Service & WebRTC PTZ](https://github.com/xnorpx/keeppeek/wiki/demo-videos#plug-in-your-own-ai-simple-python-detection-service--webrtc-ptz) | [External analysis](https://github.com/xnorpx/keeppeek/wiki/external-analysis)                                                           | Real server + Python AI   | `events.desktop.python-ai-detection`   |
| [Complete first-run setup](https://github.com/xnorpx/keeppeek/wiki/demo-videos#complete-first-run-setup)                                                                                 | [Get started](https://github.com/xnorpx/keeppeek/wiki/get-started)                                                                       | Storybook interactive     | `setup.desktop.first-run`              |
| [Add a verified camera](https://github.com/xnorpx/keeppeek/wiki/demo-videos#add-a-verified-camera)                                                                                       | [Get started](https://github.com/xnorpx/keeppeek/wiki/get-started)                                                                       | Real server + RTSP        | `cameras.desktop.add-wizard`           |
| [Set up a camera with catalog context](https://github.com/xnorpx/keeppeek/wiki/demo-videos#set-up-a-camera-with-catalog-context)                                                         | [Camera controls](https://github.com/xnorpx/keeppeek/wiki/camera-controls)                                                               | Storybook interactive     | `cameras.desktop.catalog-guided-setup` |
| [Manage credentials, camera grants, and sessions](https://github.com/xnorpx/keeppeek/wiki/demo-videos#manage-credentials-camera-grants-and-sessions)                                     | [Authentication](https://github.com/xnorpx/keeppeek/wiki/authentication)                                                                 | Storybook interactive     | `settings.desktop.access`              |
| [Operate PTZ, motion detection, and Talk](https://github.com/xnorpx/keeppeek/wiki/demo-videos#operate-ptz-motion-detection-and-talk)                                                     | [Camera controls](https://github.com/xnorpx/keeppeek/wiki/camera-controls)                                                               | Storybook interactive     | `camera.desktop.details-ptz`           |
| [Add nine cameras and watch the live wall](https://github.com/xnorpx/keeppeek/wiki/demo-videos#add-nine-cameras-and-watch-the-live-wall)                                                 | [Introduction](https://github.com/xnorpx/keeppeek/wiki/introduction), [Live wall](https://github.com/xnorpx/keeppeek/wiki/live-wall)                                        | Real server + 9 RTSP      | `peek.desktop.live-wall`               |
| [Edit dashboard layouts, wall display, and audience scope](https://github.com/xnorpx/keeppeek/wiki/demo-videos#edit-dashboard-layouts-wall-display-and-audience-scope)                   | [Live wall](https://github.com/xnorpx/keeppeek/wiki/live-wall)                                                                           | Storybook interactive     | `peek.desktop.layout-editor`           |
| [Review what just happened](https://github.com/xnorpx/keeppeek/wiki/demo-videos#review-what-just-happened)                                                                               | [Feature guide](https://github.com/xnorpx/keeppeek/wiki/feature-guide)                                                                   | Storybook interactive     | `peek.desktop.history-keep`            |
| [Inspect details with digital zoom and pan](https://github.com/xnorpx/keeppeek/wiki/demo-videos#inspect-details-with-digital-zoom-and-pan)                                               | [Digital zoom and pan](https://github.com/xnorpx/keeppeek/wiki/digital-zoom)                                                             | Storybook interactive     | `viewer.desktop.digital-zoom`          |
| [Review recorded footage and export evidence in Keep](https://github.com/xnorpx/keeppeek/wiki/demo-videos#review-recorded-footage-and-export-evidence-in-keep)                           | [Recording and evidence](https://github.com/xnorpx/keeppeek/wiki/recording-and-evidence)                                                 | Storybook interactive     | `keep.desktop.timeline-export`         |
| [Filter events, inspect detail evidence, and review Activity](https://github.com/xnorpx/keeppeek/wiki/demo-videos#filter-events-inspect-detail-evidence-and-review-activity)             | [Events and activity analytics](https://github.com/xnorpx/keeppeek/wiki/events-and-activity), [Native events](https://github.com/xnorpx/keeppeek/wiki/native-camera-events) | Storybook interactive     | `events.desktop.search-review`         |
| [Configure, issue, preview, and revoke a guest review link](https://github.com/xnorpx/keeppeek/wiki/demo-videos#configure-issue-preview-and-revoke-a-guest-review-link)                  | [Guest review links](https://github.com/xnorpx/keeppeek/wiki/guest-review)                                                               | Storybook interactive     | `share.desktop.guest-review`           |
| [Triage fleet health and diagnose a camera](https://github.com/xnorpx/keeppeek/wiki/demo-videos#triage-fleet-health-and-diagnose-a-camera)                                               | [Camera and stream health](https://github.com/xnorpx/keeppeek/wiki/camera-health)                                                        | Storybook interactive     | `health.desktop.triage-diagnosis`      |
| [Manage camera templates and bulk fleet changes](https://github.com/xnorpx/keeppeek/wiki/demo-videos#manage-camera-templates-and-bulk-fleet-changes)                                     | [Visual configuration management](https://github.com/xnorpx/keeppeek/wiki/configuration-management)                                      | Storybook interactive     | `cameras.desktop.fleet-config`         |
| [Export, stage, and validate a configuration ZIP](https://github.com/xnorpx/keeppeek/wiki/demo-videos#export-stage-and-validate-a-configuration-zip)                                     | [Export and import](https://github.com/xnorpx/keeppeek/wiki/configuration-export-import), [Backup and restore](https://github.com/xnorpx/keeppeek/wiki/backup-and-restore)  | Storybook interactive     | `settings.desktop.config-zip`          |
| [Preview recording deletion and reconcile catalog drift](https://github.com/xnorpx/keeppeek/wiki/demo-videos#preview-recording-deletion-and-reconcile-catalog-drift)                     | [Recording maintenance](https://github.com/xnorpx/keeppeek/wiki/recording-maintenance)                                                   | Storybook interactive     | `recordings.desktop.maintenance`       |
| [Configure notification rules, mobile push, and MQTT 5](https://github.com/xnorpx/keeppeek/wiki/demo-videos#configure-notification-rules-mobile-push-and-mqtt-5)                         | [Notifications and integrations](https://github.com/xnorpx/keeppeek/wiki/notifications-and-integrations)                                 | Storybook interactive     | `settings.desktop.notifications-mqtt`  |
| [Configure the direct Home Assistant Lovelace card](https://github.com/xnorpx/keeppeek/wiki/demo-videos#configure-the-direct-home-assistant-lovelace-card)                               | [Home Assistant card](https://github.com/xnorpx/keeppeek/wiki/home-assistant)                                                            | Storybook interactive     | `home-assistant.desktop.card`          |
| [Apple HomeKit (HAP) in 3 simple steps](https://github.com/xnorpx/keeppeek/wiki/demo-videos#apple-homekit-hap-in-3-simple-steps)                                                         | [Apple HomeKit camera export](https://github.com/xnorpx/keeppeek/wiki/homekit)                                                           | Storybook interactive     | `integrations.desktop.homekit`         |
| [Enable and manage the MCP server](https://github.com/xnorpx/keeppeek/wiki/demo-videos#enable-and-manage-the-mcp-server)                                                                 | [MCP server and LLM configuration](https://github.com/xnorpx/keeppeek/wiki/mcp)                                                          | Storybook interactive     | `integrations.desktop.mcp`             |
| [Set up KeepPeek with an AI agent and MCP](https://github.com/xnorpx/keeppeek/wiki/demo-videos#set-up-keeppeek-with-an-ai-agent-and-mcp)                                                 | [MCP server and LLM configuration](https://github.com/xnorpx/keeppeek/wiki/mcp)                                                          | Storybook interactive     | `integrations.desktop.agent-mcp-setup` |
| [Inspect appearance, live logs, diagnostics, and bug reports](https://github.com/xnorpx/keeppeek/wiki/demo-videos#inspect-appearance-live-logs-diagnostics-and-bug-reports)              | [Reporting bugs](https://github.com/xnorpx/keeppeek/wiki/reporting-bugs)                                                                 | Storybook interactive     | `settings.desktop.logs-diagnostics`    |

Pure reference, policy, architecture, hardware-specific protocol, and native-installer chapters
(`desktop-app.md`, `tapo.md`, `battery-cameras-and-push-ingest.md`, `configuration-reference.md`,
`upgrades-and-migrations.md`, `recording-archive-recovery.md`, `groups.md`, `how-it-works.md`,
`users-and-design-choices.md`, `release-readiness.md`, `open-source-and-licensing.md`, and
`contributing.md`) intentionally omit embedded UI walkthroughs.

## Complete first-run setup

Verify storage write checks, inspect local timezone context, claim the one-time initial remote
Administrator key, and enter the empty-fleet ready state at `/setup`.

[![Watch: first-run setup demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/setup.desktop.first-run.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/setup.desktop.first-run.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/setup.desktop.first-run.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/setup.desktop.first-run.vtt)

## Add a verified camera

Add and verify a deterministic H.264 RTSP camera through the real KeepPeek server and production
`/cameras/new` wizard, confirming video and keyframe evidence before the first save.

[![Watch: add-camera wizard demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.add-wizard.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.add-wizard.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.add-wizard.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.add-wizard.vtt)

## Set up a camera with catalog context

Discover a model, review embedded CCTV Database catalog facts, open the outbound catalog link for
deeper research, search a quiet camera manually, and review editable stream suggestions before the
first configuration write.

[![Watch: catalog-guided camera setup demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.catalog-guided-setup.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.catalog-guided-setup.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.catalog-guided-setup.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.catalog-guided-setup.vtt)

## Manage credentials, camera grants, and sessions

Create a named User credential in **Settings > Access**, scope its access to selected groups and
cameras, and revoke an active session.

[![Watch: access control demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.access.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.access.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.access.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.access.vtt)

## Operate PTZ, motion detection, and Talk

Drive continuous PTZ with explicit **Stop PTZ**, recall a saved preset, toggle camera motion
detection with verified read-back, and inspect the Administrator **Talk** speaker boundary on
`/camera`.

[![Watch: camera controls demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/camera.desktop.details-ptz.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/camera.desktop.details-ptz.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/camera.desktop.details-ptz.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/camera.desktop.details-ptz.vtt)

## Add nine cameras and watch the live wall

Start from an empty KeepPeek server, configure nine independently paced RTSP sources, watch all
nine feeds join the shared WebRTC live wall, and inspect one stream's diagnostics.

[![Watch: nine-camera live-wall demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/peek.desktop.live-wall.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/peek.desktop.live-wall.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/peek.desktop.live-wall.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/peek.desktop.live-wall.vtt)

## Edit dashboard layouts, wall display, and audience scope

Apply a 12-column dashboard preset, pin a primary tile, place an unplaced camera, adjust wall
display settings, and inspect dashboard audience scope.

[![Watch: live-wall layout editor demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/peek.desktop.layout-editor.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/peek.desktop.layout-editor.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/peek.desktop.layout-editor.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/peek.desktop.layout-editor.vtt)

## Review what just happened

Focus a live camera on Peek, then use **History** to open its timeline in Keep.

[![Watch: Peek history demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/peek.desktop.history-keep.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/peek.desktop.history-keep.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/peek.desktop.history-keep.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/peek.desktop.history-keep.vtt)

## Inspect details with digital zoom and pan

Zoom a live or recorded viewport from `1.0x` to `8.0x`, pan within picture bounds by drag and
keyboard, and reset to `1.0x` without moving physical PTZ hardware.

[![Watch: digital zoom and pan demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/viewer.desktop.digital-zoom.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/viewer.desktop.digital-zoom.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/viewer.desktop.digital-zoom.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/viewer.desktop.digital-zoom.vtt)

## Review recorded footage and export evidence in Keep

Inspect recorded spans and gaps on the UTC timeline, browse **Stories & Calendar** and
**Swimlanes**, create an evidence export with burn-in timestamps and SHA-256 verification, and
inspect bounded **Timelapse** review and silent MP4 export.

[![Watch: Keep timeline and export demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/keep.desktop.timeline-export.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/keep.desktop.timeline-export.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/keep.desktop.timeline-export.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/keep.desktop.timeline-export.vtt)

## Filter events, inspect detail evidence, and review Activity

Build a structured boolean filter in **Events**, inspect a matched card's canonical thumbnail,
bounding box, and bookmark actions, then open **Activity** to inspect bucket charts, weekday×hour
heatmaps, and CSV/JSON export.

[![Watch: events search and activity demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/events.desktop.search-review.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/events.desktop.search-review.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/events.desktop.search-review.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/events.desktop.search-review.vtt)

## Configure, issue, preview, and revoke a guest review link

Enable canonical HTTPS guest sharing policy, issue a one-time bounded link from a ready export,
preview the isolated `/share` guest surface, and revoke the grant with an audit reason.

[![Watch: guest review link demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/share.desktop.guest-review.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/share.desktop.guest-review.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/share.desktop.guest-review.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/share.desktop.guest-review.vtt)

## Triage fleet health and diagnose a camera

Inspect fleet verdicts and evidence dimensions on `/system-health`, drill into an offline camera,
and apply **Switch to TCP** on a UDP-degraded camera.

[![Watch: camera health diagnosis demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/health.desktop.triage-diagnosis.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/health.desktop.triage-diagnosis.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/health.desktop.triage-diagnosis.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/health.desktop.triage-diagnosis.vtt)

## Manage camera templates and bulk fleet changes

Inspect inherited versus overridden camera fields on `/cameras`, review templates preserving
`{secret:...}` references, preview a server-owned bulk diff, and apply it with per-camera results.

[![Watch: fleet configuration demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.fleet-config.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.fleet-config.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.fleet-config.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/cameras.desktop.fleet-config.vtt)

## Export, stage, and validate a configuration ZIP

Export the two-file `config.toml` + `secrets.toml` ZIP archive, stage a verified upload pending
explicit server restart, and observe rejection handling for an invalid archive.

[![Watch: configuration ZIP demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.config-zip.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.config-zip.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.config-zip.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.config-zip.vtt)

## Preview recording deletion and reconcile catalog drift

Preview bounded whole-recording deletion with typed `DELETE N` confirmation and durable ledger
tracking, then inspect and reconcile catalog drift on `/recordings/maintenance`.

[![Watch: recording maintenance demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/recordings.desktop.maintenance.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/recordings.desktop.maintenance.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/recordings.desktop.maintenance.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/recordings.desktop.maintenance.vtt)

## Configure notification rules, mobile push, and MQTT 5

Inspect notification rules, **Inbox**, and **History**, test bounded **Keeppeek Service** mobile
push signaling, and inspect and test the **MQTT** 5 forwarder.

[![Watch: notifications and MQTT demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.notifications-mqtt.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.notifications-mqtt.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.notifications-mqtt.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.notifications-mqtt.vtt)

## Configure the direct Home Assistant Lovelace card

Load camera sources in the Home Assistant visual card editor, switch grid columns and single-camera
layout, and focus and unfocus a live tile.

[![Watch: Home Assistant card demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/home-assistant.desktop.card.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/home-assistant.desktop.card.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/home-assistant.desktop.card.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/home-assistant.desktop.card.vtt)

## Apple HomeKit (HAP) in 3 simple steps

Set up pure-Rust Apple HomeKit (HAP) camera export in three simple steps in **Settings →
Integrations → Apple HomeKit**: enable HAP and opt in only the cameras you choose, reveal the
60-second setup QR and 8-digit PIN, and scan in Apple Home for direct LAN H.264 + Opus live view—
with zero FFmpeg and zero cloud relay. See [Apple HomeKit camera export](https://github.com/xnorpx/keeppeek/wiki/homekit).

[![Watch: Apple HomeKit export demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/integrations.desktop.homekit.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/integrations.desktop.homekit.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/integrations.desktop.homekit.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/integrations.desktop.homekit.vtt)

## Enable and manage the MCP server

Enable the embedded Streamable HTTP MCP endpoint (`POST /mcp`) as a human Administrator in
**Settings → Integrations → MCP server**, inspect read-only and write-approval policy boundaries,
review the 7-day enabled safety notice, and disable access cleanly without restarting KeepPeek.

[![Watch: MCP server management demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/integrations.desktop.mcp.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/integrations.desktop.mcp.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/integrations.desktop.mcp.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/integrations.desktop.mcp.vtt)

## Set up KeepPeek with an AI agent and MCP

Set up KeepPeek end to end using Claude, Codex, Cursor, or Gemini over KeepPeek MCP: export the
bundled `keeppeek-mcp` skill, connect the local `keeppeek mcp` stdio bridge, prompt your agent to
discover and catalog-match a camera, enter the camera password over the single-use loopback
`/mcp/secret-entry` handoff (zero passwords in chat), approve the redacted diff, and verify live
recording. See [MCP server and LLM configuration](https://github.com/xnorpx/keeppeek/wiki/mcp).

[![Watch: AI agent and MCP setup demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/integrations.desktop.agent-mcp-setup.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/integrations.desktop.agent-mcp-setup.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/integrations.desktop.agent-mcp-setup.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/integrations.desktop.agent-mcp-setup.vtt)

## Inspect appearance, live logs, diagnostics, and bug reports

Switch browser-local appearance themes, filter and pause live logs, download diagnostics, and walk
through the redacted Administrator **Report a bug** review flow.

[![Watch: logs and bug reporting demo](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.logs-diagnostics.jpg)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.logs-diagnostics.mp4)

[Watch narrated video (MP4)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.logs-diagnostics.mp4) · [English captions (VTT)](https://keeppeekdemos.blob.core.windows.net/demo-videos/demos/assets/settings.desktop.logs-diagnostics.vtt)

## Media attribution

- **Nine-camera live-wall virtual camera source:** _Big Buck Bunny_, © 2008 Blender Foundation,
  [licensed under CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
- **Street, doorway, driveway, and object-detection camera fixtures:** Intel IoT DevKit sample
  videos from
  [`intel-iot-devkit/sample-videos`](https://github.com/intel-iot-devkit/sample-videos) (pinned
  commit `57978890822836f2b4743852f04f62fc511757e4`),
  [licensed under CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). See
  [Open source and licensing](https://github.com/xnorpx/keeppeek/wiki/open-source-and-licensing) for complete fixture hashes and
  license boundaries.
