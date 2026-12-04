# 🚀 hass-foscam v0.1.0-beta.1 — Initial Beta Release

> ### 📢 Beta Release Notice
> **hass-foscam** has moved out of alpha into its first beta release!
>
> Feedback, testing, and issue reports are welcome on [GitHub Issues](https://github.com/twrecked/hass-foscam/issues).

---

## 🌟 Highlights

`v0.1.0-beta.1` consolidates all modern architecture and hardware integration features developed during the alpha phase:

### 1. Modern Async-First Architecture
- Full native coroutine execution for coordinators, state polling (5s interval), and media catalog scanning (60s interval).
- Camera actions (`async_camera_image`, `async_enable_motion_detection`, `async_perform_ptz`, etc.) `await` library calls directly without threadpool executor hops.
- Modern entity platform setup via `async_forward_entry_setups` and `CameraEntityFeature.STREAM`.

### 2. Camera Controls & Dynamic Hardware Probing
- Startup capability inspection in `updater.py` ensures only entities supported by the specific camera model are created.
- **Switches (`switch.py`):** Sleep mode, physical status LED, video flip, video mirror, night vision infrared mode, volume mute, spotlight / white light, and siren alarm.
- **Numbers (`number.py`):** Speaker device volume slider (0–100%).
- **Camera Services:** Dedicated `foscam.ptz`, `foscam.ptz_preset`, `foscam.zoom`, and `foscam.focus` services with UI targets and dropdown selectors in Home Assistant Action editors.

### 3. Media Catalog & Storage Management
- Automated clip downloads saved to `/media/foscam/<camera>` by default (or the configured Home Assistant local media directory).
- Configurable per-camera recording retention window (1–365 days) with automated daily cleanup of old local clips.
- HTTP 206 Partial Content range-request video serving for low-latency scrubbing and playback in web and mobile dashboards.
- WebSocket endpoint `foscam_library` providing rich recording metadata for the companion glance card.

### 4. Dependency Updates
- Pinned `pyfoscam` requirement to [`v0.1.0-beta.1`](https://github.com/twrecked/pyfoscam/releases/tag/v0.1.0-beta.1).
