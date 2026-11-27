# Feature guide and navigation

Use this chapter to find the part of KeepPeek that owns a task. It describes the current
application, including controls that are visible but unavailable. A design reference or generated
API type does not, by itself, mean that a feature works in the running server.

KeepPeek remains in [Alpha qualification](https://github.com/xnorpx/keeppeek/wiki/release-readiness). Availability also depends on
your role, camera grants, device capabilities, recording coverage, and browser codec support.

## Find the right screen

The desktop shell and mobile navigation lead to the same workflows. On a phone, **More** opens
Settings; Administrator-only navigation is hidden for Users.

| Screen                      | Route                              | Use it for                                                                                                                                                     | Read next                                                        |
| --------------------------- | ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Dashboard, also called Peek | `/`                                | Watch the fleet, select a saved dashboard, arrange cameras, and adjust wall display settings.                                                                  | [Live wall](https://github.com/xnorpx/keeppeek/wiki/live-wall)                                      |
| Viewer                      | `/viewer`                          | Focus on a camera, switch feeds, listen to supported audio, and enter History.                                                                                 | [Live wall](https://github.com/xnorpx/keeppeek/wiki/live-wall), [digital zoom](https://github.com/xnorpx/keeppeek/wiki/digital-zoom)   |
| Keep                        | `/keep`                            | Investigate a recorded day, seek to an exact moment, inspect gaps and events, and create evidence exports.                                                     | [Recording and evidence](https://github.com/xnorpx/keeppeek/wiki/recording-and-evidence)            |
| Events                      | `/events`                          | Search stored events by time, camera, type, source, zone, confidence, image availability, and text. Review or dismiss events and open their recording context. | [Recording and evidence](https://github.com/xnorpx/keeppeek/wiki/recording-and-evidence)            |
| Cameras                     | `/cameras`                         | Inspect the inventory and open camera configuration. Start discovery or manual setup at `/cameras/new`.                                                        | [Camera controls](https://github.com/xnorpx/keeppeek/wiki/camera-controls)                          |
| Camera details              | `/camera`                          | Inspect and edit the selected camera and use the device controls it advertises.                                                                                | [Camera controls](https://github.com/xnorpx/keeppeek/wiki/camera-controls)                          |
| System health               | `/system-health`                   | Diagnose recorder, storage, camera, stream, and integration health. Open an individual camera for detailed evidence.                                           | [Camera and stream health](https://github.com/xnorpx/keeppeek/wiki/camera-health)                   |
| Camera health               | `/system-health/camera/[cameraId]` | Inspect lifecycle, stream progress, and recording evidence for one camera.                                                                                     | [Camera and stream health](https://github.com/xnorpx/keeppeek/wiki/camera-health)                   |
| Settings                    | `/settings`                        | Manage server configuration, dashboards, storage, backups, access, events, and integrations.                                                                   | [Visual configuration management](https://github.com/xnorpx/keeppeek/wiki/configuration-management) |
| Logs                        | `/settings/logs`                   | Inspect live server and browser logs and collect diagnostics.                                                                                                  | [Reporting bugs](https://github.com/xnorpx/keeppeek/wiki/reporting-bugs)                            |
| Recording integrity         | `/recordings`                      | Inspect recording coverage, gaps, and integrity before opening maintenance.                                                                                    | [Recording maintenance](https://github.com/xnorpx/keeppeek/wiki/recording-maintenance)              |
| Recording maintenance       | `/recordings/maintenance`          | Inspect recording integrity and explicitly plan and confirm maintenance.                                                                                       | [Recording maintenance](https://github.com/xnorpx/keeppeek/wiki/recording-maintenance)              |
| Initial setup               | `/setup`                           | Complete the first-run setup workflow.                                                                                                                         | [Get started](https://github.com/xnorpx/keeppeek/wiki/get-started)                                  |

Camera and event links carry the selected identity and, when appropriate, a timestamp. Keep those query parameters when sharing a
deep link. A link does not grant its recipient permission to view the camera.

## From live view to evidence

1. Select a camera in Dashboard or Viewer and inspect whether its live stream is advancing.
2. Use **History** to enter Keep, or open an event's recording context from Events.
3. Check the selected camera, date, and UTC time. A gap means recorded coverage is absent for that
   interval; a loaded player or thumbnail is not proof of continuous recording.
4. Seek, play, and zoom to investigate. Digital zoom changes the browser view; PTZ moves a physical
   camera and has separate capability and permission requirements.
5. Review the event, add the supported bookmark or evidence selection, and export the needed
   interval. Check the export result and retained coverage before relying on the file.

For controls, limits, time handling, and failure states, use
[Recording and evidence](https://github.com/xnorpx/keeppeek/wiki/recording-and-evidence). For missing footage, start with
[camera health](https://github.com/xnorpx/keeppeek/wiki/camera-health), then use [maintenance](https://github.com/xnorpx/keeppeek/wiki/recording-maintenance) or
[archive recovery](https://github.com/xnorpx/keeppeek/wiki/recording-archive-recovery) when the evidence points to stored data.

## Find a setting

Settings presents sections on desktop and a focused section index on mobile. Saving a draft,
applying a change to a running camera, and restarting the server are distinct actions; inspect the
reported result rather than assuming that a successful file write proves activation.

| Settings area       | What it controls                                                                                                                                         | Documentation                                                                                                |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Dashboards          | Saved layouts, camera placement, audience, and wall presentation/resource choices.                                                                       | [Live wall](https://github.com/xnorpx/keeppeek/wiki/live-wall)                                                                                  |
| Storage & retention | Recording paths, retention, pressure thresholds, policies, and maintenance.                                                                              | [Configuration reference](https://github.com/xnorpx/keeppeek/wiki/configuration-reference), [recording maintenance](https://github.com/xnorpx/keeppeek/wiki/recording-maintenance) |
| Backup & restore    | Backup lifecycle, uploads, restore planning, activation, and rollback evidence.                                                                          | [Backup and restore](https://github.com/xnorpx/keeppeek/wiki/backup-and-restore)                                                                |
| Event sources       | Read-only catalog and origin context. The live source registry is unavailable; configure native adapters through the camera/configuration workflows.     | [Native events](https://github.com/xnorpx/keeppeek/wiki/native-camera-events), [external analysis](https://github.com/xnorpx/keeppeek/wiki/external-analysis)                      |
| Groups              | The declared group model and its current unavailable runtime controls.                                                                                   | [Groups: current status](https://github.com/xnorpx/keeppeek/wiki/groups)                                                                        |
| Notifications       | Rules, delivery destinations, history, and errors.                                                                                                       | [Notifications and integrations](https://github.com/xnorpx/keeppeek/wiki/notifications-and-integrations)                                        |
| Access              | Named credentials, Administrator/User roles, camera grants, and session revocation.                                                                      | [Authentication](https://github.com/xnorpx/keeppeek/wiki/authentication)                                                                        |
| Integrations        | MQTT configuration and connection evidence, alongside reference cards whose configuration is unavailable. Home Assistant setup is documented separately. | [Notifications and integrations](https://github.com/xnorpx/keeppeek/wiki/notifications-and-integrations), [Home Assistant](https://github.com/xnorpx/keeppeek/wiki/home-assistant) |
| Appearance & time   | Dark, Light, or Match system appearance and the browser's time and reduced-motion context.                                                               | [Visual configuration management](https://github.com/xnorpx/keeppeek/wiki/configuration-management)                                             |
| System & updates    | Server version and health context and the explicit restart action. Follow the documented upgrade procedure to replace the server.                        | [Upgrades](https://github.com/xnorpx/keeppeek/wiki/upgrades-and-migrations)                                                                     |
| Logs & diagnostics  | Live logs and downloadable diagnostic evidence.                                                                                                          | [Reporting bugs](https://github.com/xnorpx/keeppeek/wiki/reporting-bugs)                                                                        |

## Set appearance and inspect system context

For appearance, open **Settings > Appearance & time** and select **Dark**, **Light**, or
**Match system**. The choice applies immediately and is saved in this browser when local storage
is available; it does not change another browser or the server configuration. Video surfaces stay
dark. Without a saved preference, the interface starts in Dark mode.

The browser's reported time zone and reduced-motion preference are context, not server settings.
Server time zone, clock format, week-start preferences, and an alternate interface language are
not configurable through this panel. Keep's UTC selection and export timestamps retain their
documented meaning. **System & updates** shows server evidence and supports restart; an automatic
update check or update-channel selector is not available. Use the [upgrade procedure](https://github.com/xnorpx/keeppeek/wiki/upgrades-and-migrations).

## Choose an event or integration path

- **Record without analytics:** No detector or notification service is required for recording and
  playback.
- **Use camera analytics:** Enable a supported native adapter and verify real events and its
  connection health. Camera support differs by model and firmware.
- **Use external analysis:** Run a separate service that subscribes to media and publishes events
  through the API. KeepPeek does not install or manage detector models in its core.
- **Send alerts or automate:** Match committed events with notification rules, use Pushover where
  configured, or forward normalized events through MQTT. A rule match and successful delivery are
  different states. The notification rule's Forwarder action is currently unavailable; the MQTT
  integration is configured separately.
- **Embed a camera in Home Assistant:** Use the direct browser card with an appropriate named
  credential and browser-to-recorder connectivity.
- **Connect an AI assistant or MCP client:** Use the local `keeppeek mcp` `stdio` bridge or enable
  the opt-in `POST /mcp` endpoint to inspect health, logs, events, and coverage or preview and
  apply configuration changes with explicit approval. See
  [MCP server and LLM configuration](https://github.com/xnorpx/keeppeek/wiki/mcp).

The integration chapters explain their requirements and failure behavior. Protocol scenarios that
describe future client possibilities are not an installation checklist for a shipped service.

## Understand unavailable controls

Read the reason shown by an unavailable control. Do not interpret an unavailable count as zero,
a saved configuration as a healthy connection, or advertised camera support as a successful
operation. Live participant groups remain unavailable. Browser Talk works only for an
Administrator on a camera with a confirmed speaker; see [Camera controls](https://github.com/xnorpx/keeppeek/wiki/camera-controls).

Camera access labels, dashboard audiences, and planned live participant groups are different
concepts. [Groups](https://github.com/xnorpx/keeppeek/wiki/groups) explains that distinction. The
[release-readiness chapter](https://github.com/xnorpx/keeppeek/wiki/release-readiness) records remaining qualification boundaries;
[reporting bugs](https://github.com/xnorpx/keeppeek/wiki/reporting-bugs) explains how to capture a reproducible failure safely.
