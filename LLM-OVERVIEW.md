# LLM-OVERVIEW — tablo
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Automated media processing and file-renaming pipeline for Tablo Over-The-Air (OTA) video recordings. It processes raw video files/streams from legacy network Tablo units or 4th Generation Tablo USB drives (firmware 2.2.55+), queries TVMaze for metadata/EPG information, handles commercial removal, standardizes Plex-compliant naming conventions (`Show Name - S01E02 - Episode Title.mp4`), and orchestrates network delivery or local library integration.

## Machine & Host Ownership
Supports single-host and dual-device architectures:
- **Mac mini**: Primary processing, metadata lookup, commercial removal, direct drive mounting, or acting as network receiver (`macmini/network_receiver.py`).
- **Raspberry Pi 4 (RPi4)**: USB auto-processor node (`rpi4/auto_tablo_processor.py`, `rpi4/usb_monitor.service`, `rpi4/setup_rpi4.sh`) for detecting Tablo USB drives on insertion and syncing raw recordings over the network to the Mac mini host.
- Project Contract: Defined in `homelab.yaml` as service `tablo` under owner `homelab`.

## What is actually built
- **Core Pipeline Core Engine (`src/`)**:
  - `src/pull_from_tablo.py`: Legacy network extraction over HLS stream endpoints, downloading chunks, invoking commercial removal, and generating metadata.
  - `src/pull_from_tablo_drive.py`: Direct USB drive mode processing for 4th-gen Tablo devices blocking direct HTTP APIs (403 Forbidden on firmware 2.2.55+).
  - `src/identify_and_rename.py`: Matches raw recordings against local metadata/EPG data to standardize show names, season, and episode numbers.
  - `src/epg_cache.py`: Interacts with TVMaze API using `TVMazeCache` class to fetch and locally cache EPG schedules (`User-Agent: TabloAutoRenamer/1.0`).
  - `src/tablo_auth.py`: Modern auth handler (`TabloAuth`) managing discovery, pairing, and session authentication for 4th generation firmware.
- **Mac mini Receiver Subsystem (`macmini/`)**:
  - `macmini/network_receiver.py`: Network daemon listening for incoming synced recordings from remote RPi4 nodes, executing TVMaze metadata lookups, and invoking standard processing.
  - `macmini/setup_macmini.sh`: Installation script configuring dependencies and paths under `/opt/tablo/`.
- **RPi4 Edge Processor (`rpi4/`)**:
  - `rpi4/auto_tablo_processor.py` (`TabloRPi4Processor`): Listens for udev events on USB drive insertion, reads config (`/opt/tablo/config.yaml`), tracks state, and syncs raw media to the Mac mini target host (`mac_mini_host`).
  - `rpi4/usb_monitor.service`: systemd unit triggering processor execution.
- **Configuration & Helpers**:
  - `config.yaml`: Sets operational mode (`network` vs `direct_drive`), path directories (`raw_dir`, `clean_dir`, `meta_dir`, `epg_dir`, `logs_dir`), drive mount points (`/Volumes/Tablo`), and network host settings.
  - `homelab.yaml`: Homelab project contract (`schema: homelab.project/v1`).
  - `install.sh`: Environment bootstrapping script.
  - `test_tablo.py`: Connectivity test script diagnosing endpoint responses (`/pvr/`, `/server/info`, `/api/`) across custom User-Agent headers.

## Canonical entry points
- **Manual Batch Pipeline**: `./scripts/run_all_once.sh`
- **RPi4 Auto-Processor Service**: `rpi4/auto_tablo_processor.py` via `rpi4/usb_monitor.service`
- **Mac mini Receiver**: `macmini/network_receiver.py`
- **Tablo Network Extraction**: `python3 src/pull_from_tablo.py`
- **Direct Drive Extraction**: `python3 src/pull_from_tablo_drive.py`
- **Connectivity Diagnostic**: `python3 test_tablo.py <TABLO_IP>`
