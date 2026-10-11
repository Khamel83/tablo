# LLM-OVERVIEW — tablo
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

Tablo Auto-Renamer v1.1 — a batch automation pipeline that ingests OTA TV recordings from Tablo DVR USB drives, identifies episodes via TVMaze EPG data, strips commercials, and outputs Plex-compatible files with correct `Show - S01E02 - Title.mp4` naming. Supports two ingestion modes: **network pull** (legacy Tablo devices over HTTP) and **direct drive** (4th-gen Tablo with locked firmware ≥2.2.55 that blocks HTTP access). A two-device architecture (RPi4 + Mac Mini) handles drive detection, file transfer, and final processing. No web server, no database, no API routes — purely file-based batch processing with JSON state files and YAML configuration.

**No `AGENTS.md` is present in the repository.** The header references it as the authority for agent behavior, but it does not exist. The `homelab.yaml` project contract is the closest governance document.

## Machine & Host Ownership

The `homelab.yaml` contract declares `lifecycle: development`, `monitoring.state: standby`, and `runtime.production.host: unknown` / `managed_by: unknown` — no production host is assigned. The code and setup scripts target two machines: **RPi4** (USB drive detection, copying, network sync) and **Mac Mini** (receiving, processing, Plex output). The RPi4 systemd service (`rpi4/usb_monitor.service`) and log path `/var/log/tablo_processor.log` confirm RPi4 as the always-on detection host. The Mac Mini receiver logs to `/opt/tablo/logs/network_receiver.log` and imports from `/opt/tablo/src`, confirming it as the processing host. No other hosts are evidenced.

## What is actually built

### Core pipeline modules (`src/`)

| Module | Class | Role |
|---|---|---|
| `src/tablo_auth.py` | `TabloAuth` | Discovery, pairing, and session auth for 4th-gen Tablo. Uses `requests.Session` with browser-mimicking headers (Chrome 91 UA, `Accept: application/json`). Default port 80. Stores `auth_token` and `device_id`. |
| `src/pull_from_tablo.py` | `TabloPuller` | Network-mode ingestion. Discovers recordings via Tablo HTTP API, downloads HLS streams, removes commercials, writes metadata. Manages paths: `raw_dir`, `clean_dir`, `meta_dir`, `epg_dir`, `logs_dir`. Persists state via JSON. |
| `src/pull_from_tablo_drive.py` | (direct drive puller) | Direct-drive-mode ingestion. Reads recordings from mounted USB drive filesystem instead of HTTP. Referenced in README and config but source not fully shown. |
| `src/epg_cache.py` | `TVMazeCache` | Fetches TVMaze schedule data and caches locally for episode matching. Uses `requests.Session` with `TabloAutoRenamer/1.0` UA. Parses dates via `dateutil.parser`. |
| `src/identify_and_rename.py` | `RecordingIdentifier` | Matches recordings to EPG cache entries and renames to Plex convention. Imported by `macmini/network_receiver.py`. |

### Two-device orchestration

**RPi4 side** (`rpi4/auto_tablo_processor.py` — `TabloRPi4Processor`):
- Detects Tablo USB drive mount, copies recordings to local staging, syncs to Mac Mini over network.
- Reads `config.yaml` for `network.mac_mini_host` and path configuration.
- Persists processing state in JSON to avoid re-copying.
- Deployed via `rpi4/setup_rpi4.sh` and managed by `rpi4/usb_monitor.service` (systemd unit for hotplug detection).
- Logs to `/var/log/tablo_processor.log`.

**Mac Mini side** (`macmini/network_receiver.py` — `MacMiniReceiver`):
- Receives synced recordings from RPi4, runs identification/renaming via `RecordingIdentifier` and `TVMazeCache` imported from `/opt/tablo/src`.
- Reads `config.yaml` for path and network settings.
- Logs to `/opt/tablo/logs/network_receiver.log`.
- Deployed via `macmini/setup_macmini.sh`.

### Configuration

- **`config.yaml`** — primary runtime config. Keys observed: `tablo.mode` (`direct_drive` or network), `direct_drive.mount_point`, `paths.{raw_dir,clean_dir,meta_dir,epg_dir,logs_dir}`, `network.mac_mini_host`.
- **`homelab.yaml`** — homelab project contract (schema `homelab.project/v1`). Declares project metadata, monitoring standby, no production host, no health checks, no dependencies, no secrets references. Event sink: `homelab-api:/observations`. Evidence policy: `sanitized`. Docs index: `README.md`. Operations doc: `docs/OPERATIONS.md` (referenced but not present in tree).
- **`requirements.txt`** — Python dependencies (not shown in full; imports confirm `requests`, `pyyaml`, `python-dateutil`).

### Supporting files

- `install.sh` — top-level installation entry point.
- `scripts/run_all_once.sh` — one-shot pipeline execution (weekly workflow per README).
- `test_tablo.py` — connectivity diagnostic. Tests multiple user agents and endpoints (`/`, `/pvr/`, `/server/info`, `/discover`, `/api/`, `/recordings`, `/broadcasts`) against Tablo on port 18080.
- `CONTEXT.md`, `DIRECT_DRIVE_SETUP.md`, `RPI4_MAC_SETUP.md` — setup and architecture documentation.
- `README.md` — primary docs index (referenced by `homelab.yaml`).

### Data model

No database. State is JSON files on disk (loaded/saved via `_load_state()` pattern in each processor class). EPG data cached as JSON in `epg_dir`. Configuration is YAML. No ORM, no migrations, no schema versioning.

### Dependencies

- **Python 3** with `requests`, `pyyaml`, `python-dateutil` (confirmed by imports).
- **External services**: Tablo HTTP API (port 18080 for discovery, port 80 for 4th-gen auth), TVMaze API (EPG data).
- **System**: systemd (RPi4 USB monitor), Plex (output target, not integrated in code).

## Canonical entry points

| Entry point | Purpose | Host |
|---|---|---|
| `./install.sh` | Full installation | Either (dev) |
| `./scripts/run_all_once.sh` | One-shot pipeline run (weekly workflow) | Mac Mini |
| `rpi4/auto_tablo_processor.py` | USB detect → copy → sync to Mac Mini | RPi4 |
| `rpi4/usb_monitor.service` | systemd hotplug trigger for processor | RPi4 |
| `macmini/network_receiver.py` | Receive → identify → rename → output | Mac Mini |
| `test_tablo.py` | Tablo connectivity diagnostic | Any |
| `src/pull_from_tablo.py` | Network-mode ingestion library | Mac Mini |
| `src/pull_from_tablo_drive.py` | Direct-drive ingestion library | Mac Mini |
| `src/tablo_auth.py` | 4th-gen Tablo auth handler | Mac Mini |
| `src/epg_cache.py` | TVMaze EPG fetch/cache | Mac Mini |
| `src/identify_and_rename.py` | Episode matching and Plex renaming | Mac Mini |

**Gotchas:**
- `homelab.yaml` references `docs/OPERATIONS.md` which is absent from the tree — do not assume it exists.
- `homelab.yaml` declares `monitoring.state: standby` and no production host — this is a development-lifecycle project, not production-deployed.
- The status probe is disabled; no live runtime data is available. All claims are grounded in source code and config only.
- 4th-gen Tablo firmware ≥2.2.55 blocks HTTP (403) — network mode will fail on these devices; direct drive mode is the only path.
- `config.yaml` was not fully shown; only keys referenced in code samples are confirmed.

<!-- janitor:brief-provenance
{"body_sha256": "825efb534d226dbd790284f3d9133f58388723dfb1826cf5685e0ef3b2eefc1b", "default_branch": "main", "generated_at": "2026-10-04T13:16:59+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "cda8acbceb7880831e55f7cf809cd908e193810904dd5c296ee968b8a6161423", "README.md": "e765b1f11307682a5934424248988c7c75f1aeabde9920107aa3052b08afa5b2", "homelab.yaml": "06feec97128d455be05c38c1727cffff5e4875dab7af972e04ea67c08572ed3f", "macmini/network_receiver.py": "9086b67da5d345385b4e6f4fe66a16cb6a3b6a2ca251825eefab05a4e1bcc798", "rpi4/auto_tablo_processor.py": "ffffec158b00365edb7c40581e9819b95a64c3fe9790fc4c87aa2a918b79ba9f", "src/epg_cache.py": "ee01f42f9db8c3f34255c4a5ce3a07f49e2a6d969a9902f65b3caba7302b9974", "src/pull_from_tablo.py": "ab619d3e7fd500656db33e2eac0371b93aeedeef762f678f287606ab8e1110b9", "src/tablo_auth.py": "fd33e4f2c755830ddcad4f2721140edf039e06ad8fa6915dad39c9266f58169b", "test_tablo.py": "b6b8f8e4a4ea352752ad901d6a186618602cc5bcc404c12b12aab1b993b1ff3b"}, "lifecycle": "archived", "observed_default_branch_sha": "21e10d5fa6d0c1eaad38996bea415f2bdf24549c", "origin_repository": "Khamel83/tablo", "prompt_sha256": "92fb46b4977ac775e26fae87f5b8febb634d7bb7acb8452240ed2a7b2d95a8dc", "repository": "Khamel83/tablo", "repository_id": "R_kgDOQWZZmQ", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T13:16:03+00:00", "source_sha": "7fb16a0cf328769e9d13e1c30964df0b5f306026", "source_status": "local_commit", "visibility": "public"}
-->
