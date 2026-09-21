# LLM-OVERVIEW — tablo
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Automated media ingestion, commercial removal, and cataloging pipeline designed to extract Over-The-Air (OTA) television recordings from Tablo DVR hardware and organize them into Plex-compliant directory and file structures (`Show Name - S01E02 - Episode Title.mp4`). Features dual-mode extraction: legacy network extraction via HTTP/HLS streaming, and Direct Drive USB extraction for 4th Generation Tablo devices running firmware 2.2.55+ (which restricts local HTTP API access with 403 Forbidden errors).

## Machine & Host Ownership
- **Homelab Service Contract (`homelab.yaml`)**:
  - Registered as `project.id: tablo` under owner `homelab` with `lifecycle: development`.
  - Production runtime is currently undeclared (`runtime.production.host: unknown`, `managed_by: unknown`, unit `tablo`).
  - Observability configured to send events to `homelab-api:/observations` with sanitized evidence policy; monitoring state is `standby`.
- **Configured Target Hosts**:
  - **Raspberry Pi 4 (`rpi4/`)**: Hosts `auto_tablo_processor.py` running under systemd unit `usb_monitor.service` (configured via `rpi4/setup_rpi4.sh`). Detects physical Tablo USB drive insertion, reads raw captures, logs to `/var/log/tablo_processor.log`, and syncs files over the network to the Mac Mini host (`config.yaml['network']['mac_mini_host']`).
  - **Mac Mini (`macmini/`)**: Hosts `network_receiver.py` deployed at `/opt/tablo` (setup via `macmini/setup_macmini.sh`), logging to `/opt/tablo/logs/network_receiver.log`. Receives sync streams from RPi4 and runs local processing. Also functions as a standalone processing host for direct USB connections mounted at `/Volumes/Tablo` (documented in `DIRECT_DRIVE_SETUP.md`).

## What is actually built
- **Core Processing Engine (`src/`)**:
  - `src/tablo_auth.py` (`TabloAuth`): Authentication and session handler for 4th Generation Tablo devices on port 80/18080. Handles device discovery, pairing, token storage, and spoofed browser User-Agent headers (`Mozilla/5.0 (Macintosh...)`) to negotiate API access.
  - `src/pull_from_tablo.py` (`TabloPuller`): Network recording ingestion module. Discovers recordings over HTTP, downloads HLS streams, executes commercial detection/stripping, extracts metadata, and stages output across configured directory targets (`raw_dir`, `clean_dir`, `meta_dir`, `epg_dir`, `logs_dir`).
  - `src/pull_from_tablo_drive.py`: Direct drive filesystem reader. Bypasses restricted network APIs by ingesting raw recording files directly from attached Tablo USB storage volumes.
  - `src/epg_cache.py` (`TVMazeCache`): Local Electronic Program Guide caching layer. Queries external TVMaze schedule APIs using `requests` with a `TabloAutoRenamer/1.0` User-Agent and persists schedules to `epg_dir` for offline episode matching.
  - `src/identify_and_rename.py` (`RecordingIdentifier`): Reconciles recorded broadcast metadata against cached TVMaze EPG data, generating clean Plex-standard file names and directory trees.
- **Distributed Ingestion Subsystem**:
  - `rpi4/auto_tablo_processor.py` (`TabloRPi4Processor`): Daemon running on Raspberry Pi 4 with persistent state loading from `/opt/tablo/config.yaml`. Automates USB drive detection, local staging, and network transfer dispatching to the configured Mac Mini target.
  - `rpi4/usb_monitor.service`: Linux systemd service configuration for running `auto_tablo_processor.py` as an automatic background service.
  - `macmini/network_receiver.py` (`MacMiniReceiver`): Persistent listener daemon on the Mac Mini receiving transferred recordings from the RPi4 network client and triggering `TVMazeCache` and `RecordingIdentifier` pipelines.
- **Configuration & Diagnostics**:
  - `config.yaml`: Master configuration defining operating mode (`tablo.mode: direct_drive`), filesystem mount paths (`direct_drive.mount_point: /Volumes/Tablo`), target network host (`network.mac_mini_host`), and path layout (`raw_dir`, `clean_dir`, `meta_dir`, `epg_dir`, `logs_dir`).
  - `test_tablo.py`: Diagnostic network testing utility using `test_tablo_connection(ip, port=18080)` to probe Tablo HTTP endpoints (`/`, `/pvr/`, `/server/info`, `/info`, `/discover`, `/api/`, `/api/info`, `/recordings`, `/broadcasts`) across multiple browser and mobile User-Agent strings.
  - `requirements.txt`: Python runtime dependencies declaring `requests`, `pyyaml`, and `python-dateutil`.
  - `install.sh`: Shell installer setting up runtime dependencies and environment structure.

## Canonical entry points
- **Full Pipeline (Direct Drive Local Execution)**: `scripts/run_all_once.sh` — Executes direct drive extraction, metadata resolution, commercial cleaning, and Plex library renaming in a single pass.
- **RPi4 Background Daemon**: `rpi4/auto_tablo_processor.py` (or systemd management: `sudo systemctl start usb_monitor.service`) — Monitors USB ports for Tablo drive mounts and initiates synchronization to Mac Mini.
- **Mac Mini Ingestion Receiver**: `macmini/network_receiver.py` (provisioned via `macmini/setup_macmini.sh`) — Daemon listening for incoming RPi4 file synchronization and triggering local cataloging.
- **Direct Drive Ingestion**: `python3 src/pull_from_tablo_drive.py` — Manual execution of direct USB filesystem parsing and extraction.
- **Network Ingestion Engine**: `python3 src/pull_from_tablo.py` — Network-based HLS download and recording extraction client.
- **Identification & Plex Renaming**: `python3 src/identify_and_rename.py` — Standalone metadata reconciliation and file renaming pass.
- **Hardware Diagnostic Probe**: `python3 test_tablo.py` — Probes local Tablo DVR IPs to test endpoint response codes and authentication headers.
