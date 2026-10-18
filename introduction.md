# KeepPeek

> **Status:** KeepPeek is in Alpha qualification and is not yet production-ready.
> The active [Alpha gate](https://github.com/xnorpx/keeppeek/issues/145) tracks promotion evidence.

KeepPeek is a local-first network video recorder and WebRTC media gateway for IP cameras. It runs
on Linux, macOS, and Windows and keeps camera media on hardware controlled by the user without
requiring a vendor cloud relay.

The core service has a deliberately focused job:

- discover and connect supported cameras;
- ingest and record their encoded media without re-encoding it;
- store recordings as standard MP4 files;
- provide live and recorded media through WebRTC;
- keep camera, stream, recording, and server health observable;
- accept and store events from supported cameras or independent services;
- locate, review, and export bounded evidence clips;
- deliver rule-driven notifications and forward normalized events to MQTT.

KeepPeek does not require object detection or another AI service to record and review video.
Camera-native analytics can publish events directly, while optional inference, transcoding, home
automation, and commercial services connect through the open API. Recording remains useful when
those services are absent or unavailable.

The server is written in Rust for predictable, memory-safe concurrent media handling. The
first-party interface uses Svelte and runs in the browser, relying on the browser and operating
system for compatible video decoding. KeepPeek remains codec-aware without bundling a video codec
pack into the core service.

KeepPeek is developed with AI assistance through a human-directed process. AI is used as a tool for
implementation, validation, documentation, and review; design decisions and accountability remain
with people.

KeepPeek aims to remain a compact native service. Optional services own their detector runtimes,
models, and codec dependencies, so an installation can choose the extra work it needs.

## Reading the book

- [Feature guide and navigation](https://github.com/xnorpx/keeppeek/wiki/feature-guide) maps the current screens and settings to
  everyday tasks and distinguishes implemented features from unavailable controls.
- [How KeepPeek works](https://github.com/xnorpx/keeppeek/wiki/how-it-works) connects media, recording, events, persistent state,
  clients, and integrations in one overview.
- [Users and design choices](https://github.com/xnorpx/keeppeek/wiki/users-and-design-choices) explains who KeepPeek is for and why its
  product, protocol, platform, licensing, and integration boundaries exist.
- [Reporting bugs](https://github.com/xnorpx/keeppeek/wiki/reporting-bugs) describes how to file a reproducible defect and where to
  take setup questions or feature proposals.
- [Get started](https://github.com/xnorpx/keeppeek/wiki/get-started) covers installation, persistent data, secrets, and the first
  camera.
- [Authentication](https://github.com/xnorpx/keeppeek/wiki/authentication) explains roles, credentials, and camera access;
  [Camera controls](https://github.com/xnorpx/keeppeek/wiki/camera-controls) covers discovery, setup, editing, and device operations.
- [Live wall](https://github.com/xnorpx/keeppeek/wiki/live-wall) covers saved dashboards, layout sharing, kiosk display, and browser
  resource choices. [Digital zoom](https://github.com/xnorpx/keeppeek/wiki/digital-zoom) explains local inspection controls.
- [Camera and stream health](https://github.com/xnorpx/keeppeek/wiki/camera-health) defines the authoritative health model and evidence
  used across the server, API, metrics, and interface.
- [Recording and evidence](https://github.com/xnorpx/keeppeek/wiki/recording-and-evidence) explains recording policies, coverage,
  event presentation, and durable evidence exports.
- [Notifications and integrations](https://github.com/xnorpx/keeppeek/wiki/notifications-and-integrations) covers server-owned rules,
  Pushover delivery, MQTT 5 forwarding, retries, and failure isolation.
- [Native camera events](https://github.com/xnorpx/keeppeek/wiki/native-camera-events), [External analysis](https://github.com/xnorpx/keeppeek/wiki/external-analysis),
  and [Home Assistant](https://github.com/xnorpx/keeppeek/wiki/home-assistant) explain the independent integration paths.
- [Visual configuration management](https://github.com/xnorpx/keeppeek/wiki/configuration-management) and the
  [configuration reference](https://github.com/xnorpx/keeppeek/wiki/configuration-reference) cover supported settings and safe edits.
- [Backup and restore](https://github.com/xnorpx/keeppeek/wiki/backup-and-restore), [Upgrades](https://github.com/xnorpx/keeppeek/wiki/upgrades-and-migrations),
  [Recording maintenance](https://github.com/xnorpx/keeppeek/wiki/recording-maintenance), and
  [Archive recovery](https://github.com/xnorpx/keeppeek/wiki/recording-archive-recovery) cover ongoing operation and recovery.
- [Release readiness and known limitations](https://github.com/xnorpx/keeppeek/wiki/release-readiness) separates automated checks from
  the physical mixed-fleet, recovery, and soak evidence required for Alpha promotion.
- [Demo videos](https://github.com/xnorpx/keeppeek/wiki/demo-videos) shows complete workflows against the real application.
- [Open source and licensing](https://github.com/xnorpx/keeppeek/wiki/open-source-and-licensing) credits the projects KeepPeek builds
  on and explains the AGPL server and MIT API split.
- [Contributing](https://github.com/xnorpx/keeppeek/wiki/contributing) explains scope review, interoperability contributions,
  AI-assisted work, pull requests, and validation.
