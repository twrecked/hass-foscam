# 🚀 hass-foscam v0.1.0-beta.2 — Fast Media Discovery & Alarm Snapshot Controls

> ### 📢 Beta Release Notice
> **hass-foscam** `v0.1.0-beta.2` introduces high-speed media catalog refresh and native alarm snapshot controls.
>
> Feedback, testing, and issue reports are welcome on [GitHub Issues](https://github.com/twrecked/hass-foscam/issues).

---

## 🌟 Highlights

### 1. High-Speed Periodic Media Catalog Refresh
* In `updater.py`, periodic coordinator media refreshes now pass `include_snapshots=False` to `pyfoscam`.
* Bypasses scanning thousands of remote snapshot files over slow embedded camera FTP connections, drastically reducing coordinator polling latency from minutes to under a second while avoiding camera CPU and memory exhaustion.
* Thumbnails for all downloaded recordings are seamlessly preserved (auto-extracted from remuxed MP4 video clips by `pyfoscam`).

### 2. Alarm Snapshots Switch Entity
* Added a new switch entity `switch.<camera>_alarm_snapshots` on supported cameras.
* Allows toggling camera alarm snapshot capture on motion/human detection directly from the Home Assistant dashboard or automations.

### 3. Dependency Pinning
* Updated requirement to `pyfoscam @ git+https://github.com/twrecked/pyfoscam.git@v0.1.0-beta.3`.
