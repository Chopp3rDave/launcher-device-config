# launcher-device-config

Device config documents for the launcher rebuild (spec REQ-79 to REQ-93, OQ-6 = our own repository).

- `generic-v3.json` — the generic document, requested when no device-specific one exists.
- `devices/mdarcy-v3.json` — the NVIDIA Shield TV 2019 document (build codename `mdarcy`).

The launcher requests the codename document first, then `generic-v3.json`, then the copy bundled in
the app. Only the codename is part of the request; no device identifier, account or usage data is
sent. Nothing in these documents is installed or executed automatically: every catalogue entry,
removal and property override needs an explicit confirmation in the app.
