# SendSpin Multi-Room Audio for moOde

SendSpin is a synchronized multi-room audio receiver. This integration adds SendSpin as a full renderer in moOde's web UI, on par with AirPlay, Spotify, Bluetooth, and other existing renderers.

## Features

- **ON/OFF toggle** with auto-save in the Renderers page
- **Resume MPD** — optionally resume MPD playback after SendSpin disconnects
- **Config page** — configure audio format (codec/sample rate/bit depth), log level
- **Version info** — displays installed version and latest available on PyPI (cached hourly)
- **Update button** — upgrades SendSpin CLI in the background
- **DAC click fix** — optional *Keep device open* setting (SendSpin config page) that holds the audio device open after stops, preventing USB DAC relay clicks on pause/seek/skip (needs a SendSpin release containing upstream #367)
- **Metadata overlay** — shows cover art, title, artist, album using moOde's built-in `#inpsrc-indicator` (same element used by AirPlay/Spotify)
- **Native volume** — uses moOde's `_audioout` ALSA device (same as AirPlay, Spotify, MPD); volume knob works natively
- **Auto-start on boot** — honors the Renderers-page toggle (worker.php boot-time startup block; systemd service enabled)
- **Status detection** — shows active/inactive/streaming

## Requirements

- moOde 9.x or later — fork re-merged with upstream r1038 (moOde 10.3.8, Trixie); **live-verified on moOde 10.3.8** (2026-12-20)
- SendSpin client **9.1.0** (`sendspin>=9.1.0,<9.2`, installer v4.1.13) — **live-verified on this Pi 2026-12-20** against Music Assistant 2.11.1: repin upgrade from 8.0.0 kept the player identity (`moode-sendspin` / `up13cc2519`, same UUID/MAC), MA reports available+playing with `aiosendspin 10.2.2`, installer `--check` 19/19. Requires MA ≥2.10.8 (Sendspin protocol 1.0).
- **Live-verified on moOde 10.3.8** (in-place update from 10.3.7, 2026-12-20; kernel 6.18.65): installer v4.1.12 reported 11/19 after the update and `--force` repaired it to 19/19 FULLY installed (feat-bit migration 262144→524288 applied: mask 490487→750583, the −2048 being r1038's removal of the Spotify Connect bit) followed by a reboot — Renderers page shows the SendSpin section, the SendSpin config page serves HTTP 200 including the Keep device open (DAC) control, sendspin/mpd/mpd2cdspvolume/sink all active, `_audioout` still slaves to camilladsp with the Q150 Spinorama config loaded, no new PHP errors. Note: the first boot on the new kernel hung before userspace started (ping OK, no TCP listeners); a physical power-cycle cleared it and subsequent boots are normal.
- Previously **live-verified on moOde 10.3.7** (in-place update from 10.3.6, 2026-11-08; fork re-merged to upstream r1037): installer v4.1.12 reported 16/19 after the update (stock files replaced: blank Renderers page, worker handlers and header include wiped) and `--force` repaired it to 19/19 FULLY installed, followed by the mandatory reboot — Renderers page shows the SendSpin section, both services run, zero PHP errors since boot. Previously live-verified on 10.3.6 (in-place update from 10.3.5, 2026-10-12; SendSpin upgraded 2026-10-17): installer v4.1.11 reported 19/19, the `sendspin` service ran enabled with the daemon holding `_audioout`, CLI **8.0.0** pinned with the `aiosendspin>=9.1.1,<9.2` override in the uv receipt, MA 2.10.6 saw `moode-sendspin` available, and a silent playback test passed with zero errors
- Raspberry Pi 3/4/5
- Network connection to a SendSpin server (e.g., Music Assistant)
- Home Assistant (optional — for metadata display via HA polling)

The installer automatically installs Python 3, `uv` (Python package manager), and the `sendspin` CLI — no manual prerequisite installation is needed.

## Key Design Decisions

1. **No custom overlay HTML/CSS** — The metadata display uses moOde's built-in `#inpsrc-indicator` element (already in `header.php`), matching the AirPlay/Spotify display pattern exactly. Zero additional HTML/CSS footprint.
2. **Uses moOde's `_audioout` device** — Same ALSA path as AirPlay, Spotify, MPD. No separate ALSA config needed. Volume knob works natively without attenuation hacks.
3. **Minimal playerlib.js change** — the installer adds only a `FEAT_SENDSPIN` feature-flag constant to the JS library (`playerlib.js` where present, `lib.min.js` on minified 10.x deploys). The renderer switch and FECmd path are untouched — `sendspinactive` FECmd is unused; the frontend JS polls the metadata API directly instead.
4. **Stop/start matches other renderers** — Calls `vol.sh -restore`, CamillaDSP volume sync, and `sendFECmd('sspactive0')` on stop, exactly like AirPlay/Spotify/RoonBridge.

## DAC relay clicks ("keep device open")

### Why USB DACs click between tracks

Many USB DACs (SMSL/XMOS-class and similar) contain a muting relay that engages whenever the DAC loses USB audio lock. SendSpin normally closes the ALSA device the moment a stream ends (pause, stop, end of track, seek), so the DAC unlocks, the relay clicks, then it relocks and clicks again when the next stream starts. This is true even if you mute across the transition — the click is mechanical, not in the audio signal, so no server-side fade or mute can remove it. Only keeping the device open prevents the relock.

### Attempts so far

**An earlier attempt (#304, closed unmerged)** changed the SendSpin client so `clear()` and stream-end never closed the device at all. It fixed the clicks, but as a permanent default it broke amplifier power-control scripts that watch for the ALSA device to close (#233), and it pinned single-app sound cards. Maintainer review: the idea was right, but the hold must be opt-in.

**Upstream resolution (#367, merged):** the client gained `--keep-device-open <seconds|always>` (off by default = `0`, today's behaviour). When set, the device stays open playing silence after playback stops — seconds-long holds cover short pauses; `always` covers everything until the server disconnects. `--hook-start`/`--hook-stop` still fire at playback boundaries.

**Fork history — a dedicated-device workaround came first, then was retired.** Release 1 (Jun 2026) gave SendSpin its own ALSA device (`pcm.sendspin`, `type plug` → `hw`) generated by `configureAlsaForSendspin()` / `install_alsa_config()`; Release 2 added buffer tuning (`period_time 1160`, `buffer_time 4640`) to that conf for sub-millisecond sync precision. By v4.1.0 the toggle function had become a deliberate direct-hardware no-op (it logged shared/exclusive mode and returned `true`, bypassing moOde's `_audioout` `type copy` chain whose dmix IPC caused problems). Commit `e05b13dc` (Jun 28 2026) then switched SendSpin to the shared `_audioout` device used by AirPlay/Spotify/MPD, deleted the generated `sendspin.conf`, and removed the function and its installer plumbing — clicks after that point were simply tolerated. **Current code** therefore has *no* fork-side click filter: the only mitigation is the new `keep_device_open` parameter below, which is purely a pass-through to the daemon's `--keep-device-open` flag. No stock-file surgery is needed for it either, because the generated `sendspin.service` unit has always been rendered from `cfg_sendspin` params.

### Options (SendSpin → Configure → Keep device open)

| Value | Behaviour |
|---|---|
| `Close on stop (default)` | Device closes immediately on stop. Clicks on clicky DACs; frees the device for other renderers. |
| `5 seconds` | Holds the device open (silence) 5 s after stop. Covers skip/quick resume with no click. |
| `10 seconds` | As above, 10 s hold. Good general-purpose choice. |
| `30 seconds` | Covers tea-making length pauses; device releases sooner than `always`. |
| `60 seconds` | Long pause cover; still frees the device eventually. |
| `Always keep open (DAC click fix)` | Never releases while the service runs. Zero clicks. |

### Warnings

- **Device stays busy.** With any hold (especially `always`), other renderers (AirPlay, Spotify Connect, local MPD) cannot open the DAC until the hold expires or SendSpin is stopped.
- **Amp power scripts** that switch on ALSA device state (#233) will never see the device close while a hold is active — use `0` if you rely on them.
- **Power:** a held device draws power and the DAC stays awake; on battery-powered Pies this is measurable.
- **Requirements:** `--keep-device-open` needs a SendSpin release containing #367 — **not yet released** as of 2026-12-20 (PR merged to upstream `main` 2026-12-09; latest release/PyPI is 9.1.0, which does not contain it). The fork's service generator probes the installed client's `daemon --help` and only emits the flag when supported, so older clients (8.0.0, 9.1.0) run safely with close-on-stop behaviour and a warning if a hold is configured. The installer pins the client line (`>=9.1.0,<9.2`); bump the pin when a #367-containing release ships.
- **Validation:** only `0`, `always`, or a positive integer are accepted; anything else falls back to `0` when the service is regenerated.

## Installer

**`moode-sendspin-installer.sh`** — Full-featured installer with backup, uninstall, component detection, and all features. **Current version: v4.1.13** (SendSpin 9.1.0 pin `>=9.1.0,<9.2`, no aiosendspin override — retired with the repin; v4.1.12 range pin + honest Update button (patches via the button, majors via the installer); moOde 10.3.8 / r1038 support (feature-bit migration included); v4.1.9 audit fixes: SENDSPINMETA_FILE constant, ExecStopPost name sync, backup-restore stdout fix, complete uninstall; v4.1.10 minor batch: dead update-check removal, ssp-config key allowlist, setup guide fetched from repo, moode-worker.service removal; fork issue #21 fixes: confirmation prompts read from /dev/tty so piped `curl | sudo bash` installs stay answerable, SendSpin stop-hook renamed to `sendspin-spspost.sh` so moOde's stock Spotify `spspost.sh` is never installed over or deleted; idempotent re-runs — safe to run repeatedly, no duplicate DB rows; partial installations detected and repaired automatically; boot-time auto-start honors the UI toggle).

### Installation

```bash
git clone https://github.com/kiwipaulrob/moode.git
cd moode
git checkout sendspin-advanced
sudo bash moode-sendspin-installer.sh
```

The installer auto-detects the PHP version and automatically installs Python 3, `uv`, and the `sendspin` CLI if not already present. It then creates all necessary files, configures the database, enables systemd services, and creates a timestamped backup of all modified files.

You can paste either command block into moOde's built-in SSH terminal (web UI → System → SSH Terminal) instead of a separate SSH session — enter your password when prompted.

### Install from URL

```bash
curl -fsSL https://raw.githubusercontent.com/kiwipaulrob/moode/sendspin-advanced/moode-sendspin-installer.sh | sudo bash
```

> **When the installer finishes, reboot the Pi (`sudo reboot`) before doing anything else.** The installer only writes files; the running moOde worker loads them once at startup, so without a reboot the new SendSpin controls are inert and toggling them ON silently does nothing. The reboot also restarts PHP-FPM — no separate PHP restart is needed. Continue with Usage below once the Pi is back.

### Command Line Options

| Option | Description |
|--------|-------------|
| *(no flag)* | Full install — all features, config page, metadata overlay |
| `--minimal` | Minimal install — ON/OFF toggle + Resume MPD only (no config page) |
| `--check` | Check current installation status of all components (flags partial installs) |
| `--uninstall` | Uninstall — restores original moOde files from the most recent backup |
| `--force` | Skip all confirmation prompts (for automated/scripted installs) |
| `--no-backup` | Skip creating backup (for testing) |

Examples:

```bash
# Minimal install
curl -fsSL https://raw.githubusercontent.com/kiwipaulrob/moode/sendspin-advanced/moode-sendspin-installer.sh | sudo bash -s -- --minimal

# Check status
sudo bash moode-sendspin-installer.sh --check

# Uninstall
sudo bash moode-sendspin-installer.sh --uninstall
```

## Usage

> **Reboot the Pi first.** After installing — or re-running the installer after a moOde update — run `sudo reboot` and wait for the Pi to come back **before** touching the UI. The moOde worker is a long-running daemon that loads `renderer.php` only at startup: until it restarts, the SendSpin controls are inert even though every file is installed. The reboot also restarts PHP-FPM, so no separate PHP restart is needed. (Technical details under "Post-Install" below.)

1. `sudo reboot`, wait for the Pi to come back
2. Open moOde web UI → Configure → Renderers
3. Find the **SendSpin** section
4. Toggle **Service** ON and click the save arrow
5. Toggle **Resume MPD** if desired (restores MPD after SendSpin stops)
6. Click **Edit** for advanced settings (audio format, log level, updates)

### Screenshots

The SendSpin section of the Renderers page once installed (Service ON, Resume MPD ON):

![SendSpin section of the moOde Renderers page](docs/sendspin-renderers.png)

The **Edit** settings page (installed version, audio format, log level, audio device):

![SendSpin settings page](docs/sendspin-settings.png)

The metadata overlay while streaming (cover art, title/artist, label via moOde's now-playing display):

![SendSpin now-playing metadata overlay](docs/sendspin-now-playing.jpg)

The endpoint as it appears in Music Assistant's Players panel:

![moode-sendspin in Music Assistant](docs/sendspin-music-assistant.png)

Your SendSpin endpoint appears automatically via mDNS on your network. Controllers like Music Assistant discover it without additional configuration.

### Metadata troubleshooting (overlay empty while streaming)

The overlay chain is: sink polls HA → writes `/var/local/www/sendspinmeta.txt` → `command/sendspin-meta.php` serves it → `js/sendspin-display.js` renders it every 3s. If music plays but the overlay stays hidden, check in order:

1. **HA entity rename (most common).** The sink resolves the entity dynamically: it polls the last-known-good `entity_id`, falls back through `HA_ENTITY_HINTS`, and after consecutive 404s scans `/api/states` for the best `media_player.*moode*sendspin*` match (playing with a title wins). A rename heals itself within a few polls — no Pi edit needed. Cause of renames: HA appends `_2`/`_3` when a stale twin (e.g. an old dead MA player still exposed to HA) holds the base name.
2. **HA token (401).** A bad/expired `HA_TOKEN` backs off to one warning + 60s-quiet retries. Check `sudo journalctl -u sendspin-metadata-sink --no-pager | tail` for the 401 line, then set a fresh long-lived token in `/etc/systemd/system/sendspin-metadata-sink.service` (`Environment="HA_TOKEN=..."`) and `sudo systemctl restart sendspin-metadata-sink`.
The sink is HA-poll only by design (no `:8929` websocket listener/mDNS advertisement): Music Assistant does not populate the SendSpin metadata role fields, so a listener could only repeat connection bookkeeping the 3s poll already covers — and its old `client_id=` constructor broke against aiosendspin 9.x (`identity=` API with pairing store), throwing on every server connect. A native-metadata listener would need MA server support first.

3. **Quick checks.** `cat /var/local/www/sendspinmeta.txt` (cleared file = `~~~SendSpin~~~Stopped~~~0~~~~~~` means HA reports idle/unavailable — correct when nothing plays); `curl -s http://localhost/command/sendspin-meta.php` should return the same content the browser poller sees.

## Backup System

Before modifying any moOde file, the installer creates a **timestamped backup** at `/var/backups/moode-sendspin-YYYYMMDD-HHMMSS/`. Files backed up include:

- `moode-sqlite3.db` — Database snapshot before schema changes
- `sendspin.service` — Original systemd unit
- `constants.php`, `renderer.php` — Original PHP files
- `ren-config.php`, `ren-config.html` — Original renderers page
- `worker.php` — Original worker daemon
- `lib.min.js` — Original JS library

The `--uninstall` command finds the **most recent** backup and restores all files, making uninstallation safe and reversible.

### Related Backup Utilities

- [**kiwipaulrob/moode-tools**](https://github.com/kiwipaulrob/moode-tools) — Backup and restore utilities for moOde (includes scripts for database snapshots, config bundling, and system state recovery)

## What the Installer Does

| Component | File |
|-----------|------|
| Feature bitmask | `inc/constants.php` — adds `FEAT_SENDSPIN` (bit 18) |
| Lifecycle functions | `inc/renderer.php` — adds `startSendspin()`, `stopSendspin()`, `getSendspinStatus()`, `getSendspinVersion()`, `updateSendspin()`, `generateSendspinService()` |
| Renderers page controller | `ren-config.php` — POST handlers, session variables |
| Renderers page template | `templates/ren-config.html` — SendSpin section |
| Dedicated config page | `ssp-config.php` + `templates/ssp-config.html` |
| Worker job handlers + boot startup | `daemon/worker.php` — `sendspinsvc`, `sendspinrestart` cases plus a boot-time startup block that honors the UI toggle |
| Metadata overlay | `js/sendspin-display.js` — uses native `#inpsrc-indicator` (no custom HTML/CSS) |
| Pre-start hook | `commandw/sendspin-spspre.sh` — validates `_audioout` device |
| Systemd service | `/etc/systemd/system/sendspin.service` — uses `_audioout`, same device as AirPlay/Spotify/MPD |
| Database | `cfg_sendspin` table (audio format, log level) + session vars |
| Backup | `/var/backups/moode-sendspin-*/` — timestamped backup of all modified files |

## Database Schema

### Session Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `sendspinsvc` | `0` | Service ON/OFF |
| `sendspinname` | `moode-sendspin` | Endpoint name |
| `sendspin_installed` | `yes` | Installation flag |
| `mpd_was_playing` | `0` | MPD state before SendSpin start |
| `rsmafterss` | `No` | Resume MPD after disconnect |

### `cfg_sendspin` Table

| Parameter | Default | Values |
|-----------|---------|--------|
| `audio_codec` | `flac` | flac, pcm |
| `audio_rate` | `48000` | 44100, 48000, 96000 |
| `audio_depth` | `16` | 16, 24, 32 |
| `log_level` | `INFO` | DEBUG, INFO, WARNING, ERROR |
| `keep_device_open` | `0` | 0, 5, 10, 30, 60 (seconds), always |

## Post-Install: moOde Updates

If you update moOde (via System → Check for Update), core files are replaced with stock moOde versions. Re-run the installer afterward:

```bash
cd moode && git pull && sudo bash moode-sendspin-installer.sh --force
```

The installer detects partial installations (components missing after a moOde update) and reinstalls **only** the missing components — including re-patching `worker.php` and repairing the boot-time startup block. Re-running is safe and idempotent: database settings and custom files (config page, metadata overlay) survive and are never duplicated or reset. Proven 2026-11-08: the 10.3.7 update left 16/19 components and `--force` restored 19/19, followed by the mandatory reboot.

### Reboot is required

After installing (or re-running the installer after a moOde update) you **must reboot the Pi** — the same reboot required in Usage above:

```bash
sudo reboot
```

The moOde worker is a long-running PHP daemon started from `/etc/rc.local` that loads `renderer.php` **only at startup**. Until it restarts, the SendSpin service controls and the Resume MPD feature are inert even though every file is correctly installed — the installer patches the files, not the running process. moOde's own updater behaves the same way ("Update installed, restart required"). A reboot also restarts PHP-FPM, so it replaces the PHP restart step entirely.

### Never restore moOde files from the GitHub repo

The repo and a running Pi do **not** hold the same files. The GitHub repo contains **pre-build source**; a Pi holds **post-build output** produced by moOde's gulp build. The filenames are identical, so fetching a "stock" file from the repo silently downgrades the built one.

Two files the SendSpin patch touches differ, and restoring either breaks the web UI:

| File | Repo (source) | Deployed (built) |
|---|---|---|
| `www/header.php` | `<!-- build:css ... -->` markers plus ~39 individual `css/*.css` / `js/*.js` links | `css/styles.min.css` + `js/lib.min.js` (+ `main.min.*`, `config.min.js`) |
| `www/ren-config.php` | `include('footer.php')` | `include('footer.min.php')` |

Those ~39 individual assets and `footer.php` are **never deployed** — only the `.min` bundles ship. moOde answers a missing asset with **302**, not 404, so the browser receives HTML where CSS/JS was expected: every page renders completely unstyled, with nothing in the browser console or the server log to explain it. `www/js/lib.min.js` is the build artifact most people remember to exclude; it is not the only one.

Any procedure that stages "stock" files onto a Pi — including an in-place-update simulation — must skip build outputs entirely. Only build-free files are safe to restore from the repo: `www/inc/constants.php`, `www/inc/renderer.php`, `www/daemon/worker.php`, `www/templates/*.html`.

**If it has already happened**, the built file is in the automatic pre-change backup:

```bash
sudo cp -a /home/<user>/pre-update-<timestamp>/live-before-restore-header.php /var/www/header.php
sudo chown root:root /var/www/header.php && sudo chmod 755 /var/www/header.php
sudo systemctl restart php8.4-fpm     # match your Pi's PHP version
```

A built `header.php` already carries the SendSpin `<script src="js/sendspin-display.js" defer>` line, so restoring it keeps the integration intact. The installer refuses to patch a source-variant `header.php` and tells you why.

### Resolved upstream issue: aiosendspin pinned below 6.1 (fixed by the 8.0.0 upgrade)

`sendspin` 7.5.0 declares `aiosendspin[server]~=6.0.1`, which PEP 440 resolves to `>=6.0.1,<6.1.0`. `aiosendspin` 6.1.0 added `seek` and `seek_relative` to `MediaCommand`, and servers now advertise them — **Music Assistant 2.10.x** sends `seek_relative` in `supported_commands`, as does Loxone/Sonn Core 4.0.0-beta.21. On 6.0.x that value cannot be parsed, and because `supported_commands` is typed `list[MediaCommand]` the **entire `server/state` message is discarded**:

```
ERROR:aiosendspin.client.client:Failed to parse server message: {"type":"server/state",...}
mashumaro.exceptions.InvalidFieldValue: Field "supported_commands" of type list[MediaCommand] has invalid value [...]
```

Audio keeps playing (a different message), so the client still looks healthy while controller state — volume, mute, repeat, shuffle — silently stops syncing. Streams with no duration are unaffected, which makes it look source-specific rather than protocol-specific.

Tracked upstream as **Sendspin-Protocol/sendspin#280** and **#278**; resolved by the SendSpin 8.0.0 / aiosendspin 9.1.1 upgrade (2026-10-17, verified live on this Pi).

**What the installer did (v4.1.11–v4.1.12, 8.0.0 pin era):** it recorded an `--overrides` entry for `aiosendspin>=9.1.1,<9.2` in the uv tool receipt (previously `>=6.1.1,<6.2`). That was a *declared* override, not a hand-patched environment, so it also survived `uv tool upgrade` (which otherwise re-resolves straight back to 6.0.x).

**Retired with the 9.1.0 repin (v4.1.13):** `sendspin 9.1.0` itself requires `aiosendspin~=10.2.2` (which includes `seek_relative` parsing and the pairing/encryption stack), so no override is needed — and the old `>=9.1.1,<9.2` cap must not be applied, as it would fight the 9.1.0 resolution. The installer now only *removes* the stale override file (`/etc/moode-sendspin-aiosendspin.overrides.txt`) and reinstalls the pinned client so the uv receipt drops the old entry. On a 9.1.0 install there should be **no** `overrides` line:

```bash
grep overrides /root/.local/share/uv/tools/sendspin/uv-receipt.toml   # expect: no match
```

## Changelog

- **moOde 10.3.8 (r1038) re-merge** — fork rebased onto upstream r1038. Feature-bit collision resolved: upstream assigned bit 262144 to `FEAT_SOLOIST`, so `FEAT_SENDSPIN` moves to 524288 (next free bit). The installer migrates existing databases automatically (legacy SendSpin rows prove a pre-r1038 fork install: the old bit is cleared and the new bit set; native r1038 masks are untouched). Homepage display script now loads from `header.php` (the runtime serves built `footer.min.php`, so a `footer.php` edit never loads). Renderer overlay/worker handover rework in r1038 reconciled; `generateSendspinService()` copies (renderer.php + installer) verified identical, including `--keep-device-open`. Live-verified 2026-12-20 on the Pi (in-place 10.3.7→10.3.8, installer 11/19→19/19 via `--force`, reboot; first boot on kernel 6.18.65 hung pre-userspace and needed a physical power-cycle — see the r1038 runbook).

### 9.1.0 repin (installer v4.1.13)

- Repinned the SendSpin client from 8.0.0 (`>=8.0.0,<8.1`) to **9.1.0** (`>=9.1.0,<9.2`). Requires Music Assistant ≥2.10.8 (Sendspin protocol 1.0); verified against MA 2.11.1. The 8.0.0-era aiosendspin override (`>=9.1.1,<9.2`) is retired — 9.1.0 requires `aiosendspin~=10.2.2` natively. `--keep-device-open` (#367) is **not** in 9.1.0 (merged to upstream `main` only); the generator capability gate omits it safely until a containing release is pinned. **Live-verified 2026-12-20 on the Pi:** installer `--force` upgraded 8.0.0 → 9.1.0 in place, retired the stale override (uv receipt now `>=9.1.0,<9.2`, no overrides), regenerated the unit (no blank-line/`Missing '='` regression), daemon stable with MA connected (`aiosendspin 10.2.2`), playback verified. Note: unlike the 8.0.0 upgrade, this repin preserved the client identity — MA kept the existing `moode-sendspin` player with no re-registration or group/automation churn.

### 8.0.0 (2026-10-12) — previously deployed on this Pi (superseded by the 9.1.0 repin)

This release adds encryption and pairing, and needs Music Assistant 2.10 or newer.

After upgrading:

- Each player gets a new client ID, so Music Assistant sees it as a new player. You will need to re-add it to groups and update any Home Assistant automations that used the old one.
- Unpaired access is on by default, so Music Assistant and other servers let the player play without a PIN. To require pairing before playing, start the player with `--unpaired-access false`.
- `--id` is removed, so take it out of any service file or the player will not start. To run multiple players on one machine, give each one its own `--settings-dir` instead.

Breaking changes:

- #277 — Bump aiosendspin to 9.1.1 and wire up pairing/encryption (@OnFreund)

Bugfixes:

- #286 — fix(audio): treat ValueError from format probing as unsupported, raw ALSA devices (@kiwipaulrob)
- #285 — fix(settings): write settings file atomically via temp + rename (@kiwipaulrob)
- #283 — fix(utils): log fire-and-forget background task failures (@kiwipaulrob)
- #287 — fix(settings): create the identity key file with owner-only mode from the outset (@kiwipaulrob)
- #288 — fix(tui): idle the visualizer refresh once interpolation settles (@kiwipaulrob)
- #284 — fix(daemon): keep reconnecting after unexpected errors instead of exiting 0 (@kiwipaulrob)
- #282 — fix(serve): sample play_start_us from CLOCK_MONOTONIC_RAW (@kiwipaulrob)
- #279 — Fix ALSA hardware volume detection for CARD=<name> and bare sysdefault devices (@OnFreund)

Features:

- #293 — Add `--unpaired-access` option, on by default (@maximmaxim345)

Maintenance:

- #292 — Auto-label PRs and sort all labels into release notes (@maximmaxim345)
- #281 — docs: clarify daemon upgrade flow for dedicated sendspin service user (@kadykov)

### 7.6.0 (2026-10-10) — prerelease, superseded by 8.0.0

Not published to PyPI. Its changes (the seven bugfixes above plus #281, #277 and #279) all shipped in 8.0.0.

### 7.5.0 (2026-06-16)

- #255 — Reduce audible startup sync correction (@trisweb)
- #266 — Display album artwork in the TUI via `artwork@v1` (@maximmaxim345)
- #265 — Run pytest in CI (@maximmaxim345)
- #264 — Visualizer follow-up fixes (@maximmaxim345)

Older releases: https://github.com/Sendspin/sendspin-python-cli/releases

## Uninstall

```bash
sudo bash moode-sendspin-installer.sh --uninstall
```

Restores original moOde files from the most recent backup at `/var/backups/moode-sendspin-*/`. Also removes the SendSpin systemd service files and the `cfg_sendspin` database table. Backups are preserved after uninstall so you can re-install later.

## Check Status

```bash
sudo bash moode-sendspin-installer.sh --check
```

Shows which components are installed and their status.

## Files

All integration code is on the `sendspin-advanced` branch of:
`https://github.com/kiwipaulrob/moode.git`

Key documents:
- `SENDSPIN_PR.md` — Design document for moOde maintainer review (includes CLI commands, backup system)
- `SENDSPIN_RELEASE2_ROADMAP.md` — Feature status and deferred items
- `README-sendspin.md` — This file
