<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=4e4dd0a25126393b33ec1472546f8da0100e2ea68b6a9f631df448d76c7d6d31 managed=1bf9e4848f8776e1d9132c09d103355946d738f76d508fe845400740aa3fc167 -->
# LLM-OVERVIEW — tablo
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`tablo` (Tablo Auto-Renamer) is an automation pipeline designed to extract over-the-air (OTA) television recordings from Tablo DVR devices, process them, match them against broadcast schedules, and organize them into a Plex TV library (`/Users/Shared/Plex/TV/`).

The pipeline integrates commercial detection (`comskip`), audio transcription via OpenAI Whisper, TV schedule retrieval via the TVMaze API, and LLM-based disambiguation using Ollama (`llama3:8b`) to identify episodes and apply standard Plex naming conventions. It accommodates firmware restrictions on 4th-generation Tablo devices (firmware 2.2.55+ blocking `/pvr/` HTTP access) by offering three configurable operating modes in `config.yaml`:
1. `streaming`: Network HTTP extraction for legacy devices with exposed `/pvr/` endpoints.
2. `direct_drive`: Periodic local processing by plugging the Tablo USB drive directly into a macOS host.
3. `network`: A dual-device split architecture where a Raspberry Pi 4 handles USB drive mounting and file extraction, syncing recordings over the network to a Mac mini for processing and Plex ingestion.

In `homelab.yaml`, the repository is cataloged as a `homelab.project/v1` service named `Tablo` under `development` lifecycle with monitoring on `standby`.

## Machine & Host Ownership
- **Homelab Contract**: Registered as `tablo` (service kind) owned by `homelab`. Production host and process manager are marked `unknown`, runtime unit is `tablo`, and monitoring is on `standby`. There is no evidence of an active live deployment.
- **Raspberry Pi 4 (RPi4)**: Runs Linux; provisioned via `rpi4/setup_rpi4.sh` with udev auto-mount rules (`99-tablo-usb.rules`) and a systemd unit (`tablo-usb-monitor.service`). Responsible for detecting Tablo external USB drives, copying recording files, packaging `.tar.gz` archives, and transferring them to the Mac mini via rsync/SSH.
- **Mac mini**: Runs macOS (Darwin); provisioned via `macmini/setup_macmini.sh`. Runs a launchd agent (`com.tablo.network-receiver.plist`) hosting `macmini/network_receiver.py` on TCP port 2222. Executes CPU/GPU-intensive tasks including `ffmpeg`, `ffprobe`, `comskip`, `whisper`, and Ollama (`llama3:8b`), and manages the destination Plex directory.
- **Single-Host Setup**: The repository also supports running entirely on a single Mac host using `./install.sh` and `direct_drive` mode.

## What is actually built
- **Core Processing Pipeline (`src/`)**:
  - `src/epg_cache.py` (`TVMazeCache`): Downloads broadcast listings for configured networks (e.g., PBS, CBS, NBC, ABC, FOX) via the TVMaze REST API. Caches normalized episode schedules locally in `/opt/tablo/epg/` and provides time/duration matching against recordings. Tracks state in `/opt/tablo/state.json`.
  - `src/pull_from_tablo.py` (`TabloPuller`): Discovers and downloads HLS recording streams over HTTP for devices operating in legacy `streaming` mode.
  - `src/pull_from_tablo_drive.py`: Discovers and ingests recordings directly from a mounted external drive (`direct_drive` mode).
  - `src/identify_and_rename.py` (`RecordingIdentifier`): Matches clean recordings against cached EPG entries using recording start times and durations. When multiple candidates match, transcribes audio using Whisper (`base` model) and queries Ollama (`llama3:8b`) to disambiguate. Formats files into `{Show} - S{SS}E{EE} - {Title}.mp4` and relocates them to the Plex root.
- **Two-Device Network Sync Subsystem (`rpi4/`, `macmini/`)**:
  - `rpi4/auto_tablo_processor.py` (`TabloRPi4Processor`): Daemon that monitors `/media/` and `/mnt/` for Tablo filesystem structures, discovers recording folders containing `playlist.m3u8` and `.ts` files, copies them to `/opt/tablo/recordings/`, archives them, synchronizes them to the Mac mini via `rsync`, and transmits TCP socket notifications to port 2222.
  - `macmini/network_receiver.py` (`MacMiniReceiver`): Socket listener on port 2222 with directory-polling fallback on `/opt/tablo/incoming/`. Unpacks incoming tarballs, probes media metadata with `ffprobe`, creates initial metadata JSON in `/opt/tablo/meta/`, and hands off recordings to `RecordingIdentifier`.
- **System Configuration & Automation**:
  - `config.yaml`: Defines global operational mode (`streaming`, `direct_drive`, `network`), directories under `/opt/tablo/`, external tool binary names, Ollama settings, EPG network targets, and matching tolerances.
  - `scripts/run_all_once.sh`: Bash wrapper orchestrating EPG updates, recording pulls based on the selected mode, and identification/renaming.
  - `install.sh`: Python venv creation, pip dependency installation, and local directory initialization (`/opt/tablo/{raw,clean,meta,epg,logs}`).

## Canonical entry points
- `scripts/run_all_once.sh [config_file]`: Executes the complete pipeline sequentially (EPG cache update, recording pull, and episode identification/renaming).
- `python3 src/epg_cache.py [config_file] [--force]`: Updates the local TVMaze schedule cache.
- `python3 src/identify_and_rename.py [config_file]`: Processes existing recordings in `/opt/tablo/meta/`, transcribes/disambiguates candidates, and moves organized files to Plex.
- `python3 src/pull_from_tablo.py [config_file]`: Pulls recordings over HTTP from a network-connected Tablo device.
- `python3 src/pull_from_tablo_drive.py [config_file]`: Ingests recordings from a directly attached USB drive.
- `python3 macmini/network_receiver.py`: Runs the background receiver daemon on macOS (managed via launchd service `com.tablo.network-receiver`).
- `python3 rpi4/auto_tablo_processor.py`: Runs the USB drive monitor and network sync daemon on Linux/RPi4 (managed via systemd service `tablo-usb-monitor.service`).
- `install.sh`: Installs Python dependencies and initializes `/opt/tablo/` directories for standalone host usage.
- `rpi4/setup_rpi4.sh` / `macmini/setup_macmini.sh`: Automated host installation and daemon configuration scripts for the dual-device setup.
- `/usr/local/bin/tablo-status` / `/usr/local/bin/tablo-test`: Status checking and network connectivity test scripts installed on the Mac mini.
<!-- janitor:end:overview -->
