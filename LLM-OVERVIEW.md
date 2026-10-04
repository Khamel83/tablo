# LLM-OVERVIEW — tablo
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
An automated ingest, metadata identification, and renaming pipeline for Over-The-Air (OTA) television recordings captured via Tablo DVR hardware, outputting organized MP4 media formatted for Plex (`Show Name - S01E02 - Episode Title.mp4`). Supports legacy network streaming/HLS extraction as well as Direct Drive mode for 4th-generation Tablo devices running locked firmware (v2.2.55+ blocking direct HTTP access with 403 Forbidden). Supports standalone single-host execution on macOS and a distributed two-device architecture split across a Raspberry Pi 4 and a Mac mini.

## Machine & Host Ownership
- Configured across a two-device topology and standalone macOS environments:
  - **Raspberry Pi 4 (`rpi4/`)**: Runs `auto_tablo_processor.py` managed by `usb_monitor.service`. Monitors physical USB drive connections from the Tablo unit, copies raw recordings, and synchronizes them over LAN to the Mac mini.
  - **Mac mini (`macmini/` / standalone)**: Runs `macmini/network_receiver.py` to ingest synced data from the RPi4, or executes direct USB drive processing (`scripts/run_all_once.sh`) mounting Tablo drives directly (default mount point `/Volumes/Tablo`), running TVMaze EPG matching and organizing output files into Plex.
  - `homelab.yaml` records `runtime.production.host: unknown`, `managed_by: unknown`, `unit: tablo`, and `monitoring.state: standby` with project lifecycle set to `development`.

## What is actually built
- **Core Processing Pipeline (`src/`)**:
  - `src/epg_cache.py` (`TVMazeCache`): Queries TVMaze API for schedule data with cached local storage in `epg_dir` for offline episode matching and title reconciliation.
  - `src/identify_and_rename.py` (`RecordingIdentifier`): Matches raw recordings against cached EPG metadata to generate Plex-compliant season and episode naming schemes.
  - `src/pull_from_tablo.py` (`TabloPuller`): Network recording discovery and HLS stream capture for legacy Tablo devices; automates commercial skipping/detection and metadata extraction.
  - `src/pull_from_tablo_drive.py`: Direct storage extraction module reading recordings directly from mounted Tablo ext4/FAT USB drives.
  - `src/tablo_auth.py` (`TabloAuth`): Authentication and discovery module simulating Tablo web application headers to interact with 4th-generation Tablo APIs.
- **Distributed Two-Device Architecture**:
  - `rpi4/auto_tablo_processor.py` (`TabloRPi4Processor`): Daemon detecting Tablo USB drive insertion on Raspberry Pi 4, pulling recordings, tracking sync state, and transferring payloads to the Mac mini.
  - `rpi4/usb_monitor.service`: Linux systemd service unit definition for running the RPi4 processor.
  - `macmini/network_receiver.py` (`MacMiniReceiver`): Service on Mac mini receiving recordings from the RPi4, orchestrating `TVMazeCache` lookups and `RecordingIdentifier` processing.
- **Configuration & Diagnostic Tools**:
  - `config.yaml`: Defines operational mode (`direct_drive` vs network), mount point paths (`/Volumes/Tablo`), working directories (`raw_dir`, `clean_dir`, `meta_dir`, `epg_dir`, `logs_dir`), and remote network targets (`network.mac_mini_host`).
  - `homelab.yaml`: Homelab project contract (`id: tablo`, `kind: service`, `lifecycle: development`, `owner: homelab`).
  - `test_tablo.py`: Connectivity test harness probing Tablo IP addresses across ports (default 18080), endpoints (`/pvr/`, `/server/info`, `/discover`, `/api/info`), and browser User-Agents.
  - Setup scripts: `install.sh`, `rpi4/setup_rpi4.sh`, and `macmini/setup_macmini.sh`.

## Canonical entry points
- **Standalone Processing Pipeline**: `./scripts/run_all_once.sh` — Executes the complete extraction, identification, renaming, and export workflow from a directly attached drive.
- **RPi4 USB Processing Daemon**: `python3 rpi4/auto_tablo_processor.py` (or `systemctl start usb_monitor.service`) — Daemon monitoring USB drive mounts and syncing data to the Mac mini.
- **Mac Mini Network Receiver**: `python3 macmini/network_receiver.py` — Ingests and processes incoming network sync transfers from the RPi4.
- **Connectivity Diagnostics**: `python3 test_tablo.py` — Probes local Tablo network endpoints to verify API availability and firmware response codes.
- **Host Provisioning**: `./install.sh` (base dependencies), `./rpi4/setup_rpi4.sh` (RPi4 node setup), and `./macmini/setup_macmini.sh` (Mac mini node setup).
