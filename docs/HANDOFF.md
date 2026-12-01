# Token-Jet — Maintainer Handoff

**Project:** Token-Jet  
**Repo:** https://github.com/o3willard-AI/Token-Jet  
**Status:** Working MVP, handed off for ongoing maintenance and extension  
**Last updated:** 2026-11-22  

---

## What This Project Is

Token-Jet turns an NVIDIA Jetson Orin Nano 8GB into a self-contained local LLM inference server. A single installer script (25–45 min) produces:

- A llama.cpp inference server with CUDA acceleration, managed by a smart wrapper (`jetson-infer`)
- A full-featured Textual TUI for model management, Hugging Face downloads, live system stats, and chat
- A pi coding agent with tools for web search, file access, model switching, and Wi-Fi management
- Two network paths: Wi-Fi/Ethernet at `192.168.101.91` and USB-C tether at `192.168.55.1`
- Three auto-starting systemd user services: inference server, pi-web browser UI, dufs file share

**Target device:** Jetson Orin Nano 8GB, JetPack 6.x, Ubuntu 24.04, Python 3.12.3  
**Default Jetson credentials:** user `jetuser`, password `<REDACTED — fetch from KeePass>`, sudo password `<REDACTED — fetch from KeePass>`

---

## Repository Layout

```
Token-Jet/
├── jetson-infer              # Inference server manager (Python CLI, single file)
├── jetson-infer.service      # Systemd user service definition
├── pi-web.service            # pi browser UI service definition
├── dufs.service              # File server service definition
├── jetson-clocks-boot.service  # CPU/GPU clock lock (system-level)
├── nvgpu-reinit.service      # GPU module reload fix (system-level)
├── tui/                      # Textual Python TUI dashboard
│   └── token_jet_tui/
│       ├── app.py            # Textual app entry point
│       ├── config.py         # Config parsing
│       ├── store.py          # Reactive state container
│       ├── downloader.py     # HuggingFace GGUF downloader + SHA-256
│       ├── widgets/          # Reusable dashboard panels
│       └── screens/          # Full-screen modal dialogs
├── pi/                       # pi coding agent extensions (TypeScript)
│   ├── jetson-provider.ts    # Provider + tools + slash commands
│   ├── wifi-manager.ts       # Wi-Fi tools and /wifi, /secure-jet commands
│   ├── settings.json         # Default pi config (deployed to Jetson)
│   ├── wifi-manager/wifi.py  # nmcli backend (Python, outputs JSON)
│   └── ddg-search/           # DuckDuckGo search + URL fetch Node.js skill
├── scripts/
│   ├── install-local.sh      # Install directly on Jetson (recommended)
│   └── install.sh            # Remote SSH install from workstation
├── eval/
│   ├── coding-eval.py        # 5-task coding benchmark
│   └── it-eval.py            # 5-scenario IT troubleshooting benchmark
├── config/
│   └── example.toml          # Annotated config template
├── docs/                     # This directory
│   ├── HANDOFF.md            # ← this file
│   ├── hardware-setup.md     # Flashing JetPack, initial SSH setup
│   ├── model-results.md      # Benchmark results for all tested models
│   ├── resilience.md         # Watchdog and recovery architecture
│   ├── install-backlog.md    # Deferred features and known gaps
│   └── bonsai-27b.md         # Notes on 27B model limitations
├── .github/workflows/
│   └── pip-audit.yml         # CI: Python dependency vulnerability scan
└── AGENT_REFERENCE.md        # Internal architecture notes (supplement to this doc)
```

---

## Component Guide

### `jetson-infer` — Inference Server Manager

A single Python 3.12 script deployed to `~/bin/jetson-infer` on the Jetson. It is the **central control plane** for inference.

**Commands:**
```
jetson-infer start [--watchdog]   # Start server (--watchdog enables auto-restart)
jetson-infer stop                 # Graceful stop
jetson-infer status               # Show active model, endpoint, context window
jetson-infer switch <file.gguf>   # Hot-swap model (safe; holds SWITCH_LOCK)
jetson-infer usb-status           # Diagnose USB-C tether connectivity
jetson-infer list                 # List known models
```

**Key subsystems:**

**Context window calculation** — physics-based, not a crude approximation. Uses GGUF metadata (n_kv_heads, head_dim, n_layers) with the Q8_0 KV quantization coefficient:

```
bytes_per_token = 2 × n_kv_heads × head_dim × n_layers × 1
```

The trailing `× 1` is the Q8_0 bytes-per-element factor. The inference server runs with `--cache-type-k q8_0 --cache-type-v q8_0`. **If those flags ever change to FP16, change `× 1` to `× 2` or every context window will be exactly half the correct size.**

**Watchdog** — monitors two independent failure modes:
- `/health` ping every 10 seconds (server crash/hang detection)
- `/proc/meminfo MemAvailable` every 30 seconds (Jetson has no swap; memory exhaustion causes silent crashes)
- If free memory < 200 MB, restarts even if server appears healthy
- Tracks consecutive failures; exits after 10 restarts (systemd Restart=on-failure takes over)
- Respects `SWITCH_LOCK` file during manual model switches (doesn't interrupt a hot-swap)

**Model switch safety** — `jetson-infer switch` sets `/tmp/jetson-infer-switching.lock` before stopping the old server and clears it only after the new server is running. The watchdog checks for this file before triggering an auto-restart. Without this, the watchdog would race the switch and restart the old model.

**Binary routing** — models with `bonsai` in the filename use `~/llama.cpp-prism/build/bin/llama-server` (required for TYPE_41/TYPE_42 ternary quants). All others use `~/llama.cpp/build/bin/llama-server` (mainline). If the prism fork is missing, it warns and falls back; GPU inference will fail silently for ternary models.

**Watchdog always restarts to startup model** — the watchdog hardcodes the startup model (Qwen3.5-4B by default), never the last switched-to model. This is intentional: on a crash, the safest restart is the most reliable model, not whatever the user had switched to.

**Config file:** `~/.config/token-jet/config.toml`

```toml
# All fields are optional; shown with their defaults
model_dir            = "~/models"
llama_cpp_bin        = "~/llama.cpp/build/bin"
prism_llama_cpp_bin  = "~/llama.cpp-prism/build/bin"
server_host          = "127.0.0.1"
server_port          = 1234
startup_model        = ""          # Relative filename in model_dir; empty = auto-select
reasoning_budget     = 512         # 0 = no cap, -1 = unlimited
ctx_size             = 0           # 0 = auto-calculate; set to override
hf_download_timeout  = 300
```

**TOML parser fallback** — if neither `tomllib` (Python 3.11+) nor `tomli` is importable, the script has an inline regex parser for simple `key = "value"` lines. This handles the exact format the installer writes without external dependencies.

**Logs:**
- `/tmp/jetson-infer.log` — server stdout/stderr
- `/tmp/jetson-watchdog.log` — watchdog decisions and restart events
- `/tmp/jetson-infer.pid` — server PID (used by stop/switch)

---

### TUI — `tui/token_jet_tui/`

A [Textual](https://textual.textualize.io/) Python dashboard. Installed into a virtualenv at `~/.local/share/token-jet/venv/`; launched by `~/.local/bin/token-jet` (or via SSH from workstation using `~/bin/token-jet-tui`).

**Keyboard shortcuts (main screen):**

| Key | Action |
|-----|--------|
| `Ctrl+D` | Model Browser — download from HuggingFace |
| `Ctrl+S` | Model Switch — pick from local `~/models/` |
| `Ctrl+X` | Delete Model — remove local GGUF |
| `Ctrl+R` | Reset performance counters |
| `Ctrl+P` | Settings (theme, screenshot) |
| `Ctrl+Q` | Quit |

**Dashboard panels:**
- **Jetson Panel** — live RAM, CPU, GPU load, temperature (1s refresh via `/proc/stat`, `/proc/meminfo`, `/proc/hwmon/*`)
- **Performance Panel** — tokens/sec, latency per token, context usage (polled from server `/metrics`)
- **Models Panel** — downloaded GGUFs with size and estimated max context; active model marked with `▶`
- **Chat Panel** — full message history; `<think>` reasoning traces displayed as collapsible blocks

**Downloader** (`downloader.py`):
- Streams directly to disk (not buffered) — supports resume on interrupt
- SHA-256 verification runs in a background thread after download (non-blocking)
- Accepts both model repo ID (`org/repo`) and direct GGUF URL

**Hardware monitoring** — reads `/proc/hwmon/*` dynamically because the hwmon sysfs path varies by JetPack version.

**Deploying TUI changes:**
```bash
# Option A: upgrade in-place on Jetson (recommended)
ssh jetuser@192.168.101.91 "cd ~/Token-Jet && git pull && ./scripts/install-local.sh --upgrade"

# Option B: scp individual screen files for quick iteration
sshpass -p '<REDACTED — fetch from KeePass>' scp tui/token_jet_tui/screens/model_browser_screen.py \
  jetuser@192.168.101.91:~/.local/share/token-jet/venv/lib/python3.12/site-packages/token_jet_tui/screens/
```

---

### pi Coding Agent Extensions — `pi/`

The pi coding agent runs on the Jetson (not the workstation). Extensions are TypeScript files loaded at startup.

**Deployed paths on Jetson:**
- `~/.pi/agent/extensions/jetson-provider.ts` ← `pi/jetson-provider.ts`
- `~/.pi/agent/extensions/wifi-manager.ts` ← `pi/wifi-manager.ts`
- `~/.pi/agent/settings.json` ← `pi/settings.json` (deployed on fresh install only; never overwritten on upgrade)

#### `jetson-provider.ts`

Registers a local provider (`jetson-local`) pointing to `http://127.0.0.1:1234/v1`. When the server is reachable, queries it for the active model's real context window rather than using the default.

**Tools the model can call:**

| Tool | Description |
|------|-------------|
| `web_search(query, num_results, include_content, freshness)` | DuckDuckGo via ddg-search, capped at 6000 chars |
| `fetch_url(url, page, page_size)` | URL → Markdown, paginated at 3000 chars/page |
| `list_models()` | Lists `~/models/*.gguf`; active model marked with `▶` |
| `switch_model(model)` | Calls `jetson-infer switch`; reminds user to restart pi |
| `list_shared_files()` | Lists `~/shared/` drop zone |

**Slash commands the user can type:**

| Command | Action |
|---------|--------|
| `/models` | Show downloaded models |
| `/switch <filename>` | Switch active model |
| `/files` | Show shared file drop zone |
| `/wifi` | Interactive Wi-Fi manager |

**Active model indicator** — `refreshModels()` queries `/v1/models`, extracts the model filename from the ID field, and prepends `▶ ` in the picker. The extraction uses `id.split("/").pop().replace(".gguf","")` — if the server changes how it formats model IDs, this will break.

#### `wifi-manager.ts`

Wraps `pi/wifi-manager/wifi.py` (Python) which wraps `nmcli`. Provides:

- `wifi_status()`, `wifi_scan()`, `wifi_on()`, `wifi_off()`
- `wifi_connect(ssid, password)`, `wifi_disconnect()`, `wifi_forget(ssid)`
- `/wifi` slash command — interactive picker sorted by signal strength
- `/secure-jet` — confirmation-gated nuclear option: turns off radio + deletes all saved profiles → USB-only mode

**Recovery from `/secure-jet`:** plug USB-C → `ssh jetuser@192.168.55.1` → `/wifi` or `wifi_connect` tool.

**Wi-Fi SSID parsing uses `partition(":")` not `split()`** — SSID names can contain colons. `line.partition(":")` splits on the first colon only. Do not change this to `split()` or `split(":", 1)` without testing SSIDs that contain colons.

**Sudoers rule** at `/etc/sudoers.d/token-jet-wifi` (mode 440):
```
jetuser ALL=(ALL) NOPASSWD: /usr/bin/nmcli
```
Required because Wi-Fi operations need root; the pi agent runs as `jetuser` in a non-interactive SSH session.

#### `ddg-search/`

Node.js skill providing `ddg-search` and `fetch-url` binaries in `/usr/local/bin/`.

- `search.js` — DuckDuckGo scraper using the `vqd` session token flow (no API key). Fetches the vqd token from the HTML page, then issues the real query. The vqd token changes frequently; if search breaks, the vqd extraction logic is the first place to look.
- `content.js` — URL → Markdown using Readability.js + Turndown. Strips nav, ads, sidebars.
- Hard output cap: 5000 chars in `search.js`, 6000 chars in `jetson-provider.ts` (double-capped for safety).

#### `settings.json`

```json
{
  "model": "jetson-local/local",
  "enableInstallTelemetry": false,
  "PI_SKIP_VERSION_CHECK": true,
  "extensions": ["~/.pi/agent/extensions/jetson-provider.ts", "~/.pi/agent/extensions/wifi-manager.ts"],
  "skills": ["~/Token-Jet/pi/ddg-search"],
  "packages": ["npm:pi-mcp-adapter"],
  "thinkingBudgets": { "minimal": 256, "low": 512, "medium": 1024, "high": 2048, "xhigh": 4096 },
  "compaction": { "reserveTokens": 4096, "keepRecentTokens": 2048 }
}
```

This file is deployed before `pi install` runs (so `pi install` doesn't overwrite it). It is **never overwritten on `--upgrade`**. If the user has added custom providers or extensions, those survive an upgrade automatically.

**Restarting pi to pick up settings changes:** `systemctl --user restart pi-web` or kill and reopen the pi terminal.

---

### Install Scripts

#### `scripts/install-local.sh` (recommended)

Run directly on the Jetson. Idempotent; safe to re-run as `--upgrade`.

```bash
./scripts/install-local.sh           # Fresh install
./scripts/install-local.sh --upgrade # Pull latest + rebuild changed components
```

**Install order (abbreviated):**
1. Clone/pull repo
2. apt install build tools (cmake, build-essential, cuda-nvcc-13-2, libcublas-dev-13-2, python3-venv)
3. Detect CUDA path; export for CMake
4. Performance mode: `nvpmodel -m 0` (MAXN) + `jetson_clocks`
5. Build `~/llama.cpp` with CUDA (`-DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87`)
6. Build `~/llama.cpp-prism` (PrismML fork, `pr/q2_0-cuda` branch) — only if `--prism-build` flag given
7. Install TUI into `~/.local/share/token-jet/venv/`
8. Install Node.js 22 via NodeSource (if missing)
9. `pi install` (interactive; piped through `yes |`)
10. Deploy pi extensions and settings.json
11. Write sudoers rule for nmcli
12. Write systemd service files; enable and start services
13. Patch USB device mode config (RNDIS-only, `bcdDevice=0x0003`)
14. Extend USB DHCP lease to 3600s (default is 15s — too short for SSH sessions)
15. Install and enable `nvgpu-reinit.service` (see GPU Fix section below)
16. Add `~/bin` to PATH and `token-jet` alias to `~/.bashrc`

**Build job cap:** `make -j3` (not `-j4`). Each nvcc invocation consumes ~1.5 GB RAM; 4 parallel jobs × 1.5 GB = 6 GB, exhausting the 8 GB Jetson. 3 jobs is the safe maximum.

#### `scripts/install.sh`

Remote variant — run from a workstation. SSHes into the Jetson and performs equivalent steps. Useful for initial provisioning before SSH keys are set up.

```bash
./scripts/install.sh --host 192.168.101.91 --user jetuser --pass <REDACTED — fetch from KeePass>
./scripts/install.sh --host 192.168.101.91 --upgrade --self-update  # pull latest + re-exec
```

**Additional workstation artifact:** creates `~/bin/token-jet-tui` (mode 700) on the workstation with the SSH password embedded in plaintext. This is the launch shortcut for opening the TUI from the workstation. Treat it as a credential.

**SSH escaping rule** in `_ssh "..."` blocks:
- `${JETSON_PASS}`, `${JETSON_USER}` — expanded locally (intentional; injects password)
- `\$VAR` — expanded remotely
- `\$(...)` — executed remotely

---

### Systemd Services (on Jetson)

All user services live at `~/.config/systemd/user/`. Managed with `systemctl --user`.

| Service | Port | Purpose | Restart |
|---------|------|---------|---------|
| `jetson-infer` | 1234 | Inference server + watchdog | on-failure |
| `pi-web` | 30141 | pi browser UI | on-failure |
| `dufs` | 30140 | File server (`~/shared/`) | on-failure |

System services at `/etc/systemd/system/` (require `sudo`):

| Service | Purpose |
|---------|---------|
| `jetson-clocks-boot` | Lock CPU/GPU to max freq at boot |
| `nvgpu-reinit` | Reload nvgpu module after rootfs mounts (see below) |

**`jetson-infer.service`** has `TimeoutStartSec=900` (15 minutes). Jetson eMMC is slow; model loading can take 60+ seconds. Without a generous timeout, systemd kills the service before it finishes loading.

**After deploying a new `jetson-infer` binary**, the watchdog process still holds the old code. Run:
```bash
systemctl --user restart jetson-infer
```
The service itself will restart under the new binary (the watchdog is the top-level process).

---

### GPU Fix — `nvgpu-reinit.service`

**Problem:** The nvgpu kernel module probes at early boot before `/lib → /usr/lib` symlinks resolve. ACR firmware load fails with `ELOOP -40`. Result: GPU falls back to CPU-only mode (no CUDA, ~0.5 t/s instead of 20+ t/s) and no error message in dmesg at the visible level.

**Fix:** A system service runs `modprobe -r nvgpu && modprobe nvgpu` after `local-fs.target`, when the symlinks are live. Both install scripts deploy and enable this service automatically.

**Diagnosis:** If you see ~0.5 t/s throughput after a fresh flash, check `lsmod | grep nvgpu` and `dmesg | grep -i nvgpu`. If nvgpu isn't listed, the service didn't run. Enable manually:
```bash
sudo systemctl enable nvgpu-reinit
sudo systemctl start nvgpu-reinit
```

---

### USB-C Tether (`192.168.55.1`)

Jetson acts as a USB Ethernet gadget over the USB-C port. NVIDIA's default config is a 4-function composite gadget (RNDIS + ACM + UMS + ECM). That causes Windows USB subsystem to loop-enumerate indefinitely.

**Fix applied by installer:**
- RNDIS-only gadget (1 function) — `/opt/nvidia/l4t-usb-device-mode/nv-l4t-usb-device-mode-config.sh`
- `bcdDevice=0x0003` — forces Windows to flush its driver cache for this device

**USB DHCP lease** was 15 seconds by default (designed for Jetson flashing). Installer extends to 3600 seconds so SSH sessions don't drop.

**Network topology:**
```
USB-C cable → 192.168.55.0/24
Jetson: 192.168.55.1
Client: 192.168.55.100 (DHCP)
No default gateway advertised → client keeps existing internet connection
```

**Endpoints over USB:**
- Inference API: `http://192.168.55.1:1234/v1`
- pi-web: `http://192.168.55.1:30141`
- File share: `http://192.168.55.1:30140`

**macOS:** Requires [HoRNDIS](https://github.com/jwise/HoRNDIS). No built-in RNDIS support.

---

### Models

Stored at `~/models/` on the Jetson. Downloaded via the TUI (`Ctrl+D`) or manually via `wget`/`huggingface-cli`.

| Model | File | Size | Speed | Context | Use Case |
|-------|------|------|-------|---------|----------|
| Qwen3.5-4B-Coder | `Qwen3.5-4B-*.Q4_0.gguf` | 2.49 GB | ~20 t/s | 20K | Recommended default; reliable for chat, coding, and agent tasks |
| Nanbeige 4.2-3B | `Nanbeige4.2-3B-Q4_K_S.gguf` | 2.55 GB | ~18 t/s | 32K | Reasoning model; 256K training context; strong multi-step |
| MiniCPM5-1B | `MiniCPM5-1B-Q5_K_M.gguf` | ~700 MB | ~31 t/s | 32K | Speed exploration and quick Q&A only; poor at agent tasks |

**Watchdog restart model:** Qwen3.5-4B-Coder (most reliable; used as the safe fallback on any crash).

**Adding a new model:** Add an entry to the `MODELS` list in `jetson-infer`. Required fields: `name`, `path`, `size_gb`, `n_layers`, `n_kv_heads`. Optional: `speed_ts`, `description`. If GGUF metadata fields are absent, context calculation falls back to file-size estimation.

---

## Runtime Paths on Jetson

| Path | Description |
|------|-------------|
| `~/Token-Jet/` | Repo clone |
| `~/bin/jetson-infer` | Inference server CLI |
| `~/llama.cpp/build/bin/llama-server` | Mainline llama-server binary |
| `~/llama.cpp-prism/build/bin/llama-server` | PrismML fork (Bonsai ternary models) |
| `~/models/` | GGUF model files |
| `~/.local/share/token-jet/venv/` | TUI Python virtualenv |
| `~/.local/bin/token-jet` | TUI launcher |
| `~/.config/token-jet/config.toml` | Main config file |
| `~/.pi/agent/extensions/jetson-provider.ts` | pi Jetson provider |
| `~/.pi/agent/extensions/wifi-manager.ts` | pi Wi-Fi manager |
| `~/.pi/agent/settings.json` | pi settings (preserved on upgrade) |
| `~/.pi/agent/auth.json` | pi API keys (merged on install, never replaced) |
| `~/.npm-global/bin/pi` | pi coding agent binary |
| `~/shared/` | File drop zone (served by dufs on port 30140) |
| `~/.config/systemd/user/` | User service files |
| `/etc/systemd/system/jetson-clocks-boot.service` | Clock lock |
| `/etc/systemd/system/nvgpu-reinit.service` | GPU module reload fix |
| `/etc/sudoers.d/token-jet-wifi` | nmcli NOPASSWD rule |
| `/tmp/jetson-infer.log` | Inference server log |
| `/tmp/jetson-infer.pid` | Inference server PID |
| `/tmp/jetson-watchdog.log` | Watchdog restart log |
| `/tmp/jetson-infer-switching.lock` | Model switch in progress (guards watchdog) |
| `/tmp/jetson-infer-service.log` | systemd service log |

---

## Common Maintenance Operations

### Deploy `jetson-infer` changes

```bash
sshpass -p '<REDACTED — fetch from KeePass>' scp jetson-infer jetuser@192.168.101.91:~/bin/jetson-infer
sshpass -p '<REDACTED — fetch from KeePass>' ssh jetuser@192.168.101.91 "systemctl --user restart jetson-infer"
```

### Deploy pi extension changes

```bash
# jetson-provider.ts
sshpass -p '<REDACTED — fetch from KeePass>' scp pi/jetson-provider.ts jetuser@192.168.101.91:~/.pi/agent/extensions/jetson-provider.ts

# wifi-manager.ts
sshpass -p '<REDACTED — fetch from KeePass>' scp pi/wifi-manager.ts jetuser@192.168.101.91:~/.pi/agent/extensions/wifi-manager.ts

# wifi.py backend
sshpass -p '<REDACTED — fetch from KeePass>' scp pi/wifi-manager/wifi.py jetuser@192.168.101.91:~/Token-Jet/pi/wifi-manager/wifi.py

# Restart pi-web to pick up extension changes
sshpass -p '<REDACTED — fetch from KeePass>' ssh jetuser@192.168.101.91 "systemctl --user restart pi-web"
```

### Deploy settings.json

```bash
sshpass -p '<REDACTED — fetch from KeePass>' scp pi/settings.json jetuser@192.168.101.91:~/.pi/agent/settings.json
sshpass -p '<REDACTED — fetch from KeePass>' ssh jetuser@192.168.101.91 "systemctl --user restart pi-web"
```

### Deploy TUI changes

```bash
# Full upgrade (rebuilds everything — slow)
sshpass -p '<REDACTED — fetch from KeePass>' ssh jetuser@192.168.101.91 "cd ~/Token-Jet && git pull && ./scripts/install-local.sh --upgrade"

# Fast: scp individual screen files
sshpass -p '<REDACTED — fetch from KeePass>' scp tui/token_jet_tui/screens/SCREENFILE.py \
  jetuser@192.168.101.91:~/.local/share/token-jet/venv/lib/python3.12/site-packages/token_jet_tui/screens/
```

### Push to GitHub

```bash
git push https://o3willard-AI:<PAT>@github.com/o3willard-AI/Token-Jet.git main
```

The GitHub PAT is stored in the project memory file. Rotate it periodically via GitHub → Settings → Developer settings → Personal access tokens.

### Check inference server health

```bash
# From workstation
sshpass -p '<REDACTED — fetch from KeePass>' ssh jetuser@192.168.101.91 "jetson-infer status"

# From Jetson directly
journalctl --user -u jetson-infer -f
tail -f /tmp/jetson-infer.log
tail -f /tmp/jetson-watchdog.log
```

### Check all services

```bash
sshpass -p '<REDACTED — fetch from KeePass>' ssh jetuser@192.168.101.91 \
  "systemctl --user status jetson-infer pi-web dufs --no-pager"
```

### Diagnose USB tether

```bash
sshpass -p '<REDACTED — fetch from KeePass>' ssh jetuser@192.168.101.91 "jetson-infer usb-status"
```

---

## Critical Gotchas

### 1. KV cache quantization and context window calculation are coupled

`jetson-infer` runs with `--cache-type-k q8_0 --cache-type-v q8_0` (1 byte/element). The context window formula uses a `× 1` coefficient for this. If you ever change the cache type flags (e.g., to FP16), you must also change the `× 1` to `× 2` in `calculate_max_context()`, or every context window will be exactly half the correct size. The formula is in `jetson-infer` near the `bytes_per_token` calculation.

### 2. PrismML fork is required for Bonsai ternary models

Any GGUF filename containing `bonsai` routes to `~/llama.cpp-prism/build/bin/llama-server`. That binary has CUDA kernels for TYPE_41 and TYPE_42 ternary quant types. Mainline llama.cpp does not. If the prism fork isn't built, the server falls back to mainline silently — inference will run on CPU only at ~0.5 t/s with no error.

### 3. Watchdog restarts to startup model, not last-used model

This is intentional. The startup model (Qwen3.5 by default) is the most tested and reliable. If you switch to an experimental model that crashes, the watchdog brings back Qwen3.5. Set `startup_model` in `config.toml` to change this.

### 4. pi settings.json is never overwritten on upgrade

`~/.pi/agent/settings.json` is written on fresh install only. On `--upgrade`, the file is left alone. This preserves user customizations. If you change `pi/settings.json` in the repo and need to push it to an existing Jetson, you must deploy it manually (see maintenance ops above).

### 5. SWITCH_LOCK prevents watchdog race condition

During `jetson-infer switch`, the file `/tmp/jetson-infer-switching.lock` exists. The watchdog checks for this file before restarting. Never delete this file manually while a switch is in progress — the watchdog will immediately restart the old model on top of the new one.

### 6. Build parallel job cap is load-bearing

`make -j3` is intentional. Each nvcc invocation needs ~1.5 GB RAM. At 4 jobs, you exhaust the 8 GB Jetson during the build. The build will silently fail mid-way with an OOM kill. 3 jobs is the safe maximum.

### 7. Wi-Fi `partition()` vs `split()`

`wifi.py` uses `line.partition(":")` to parse nmcli output. This splits on the first colon only, which is required because SSID names can contain colons. Never change this to `split(":", 1)` or bare `split(":")` without testing against SSIDs with colons.

### 8. DuckDuckGo vqd token

The DDG scraper in `ddg-search/search.js` works by extracting a short-lived `vqd` session token from the HTML page, then using it to issue the real query. DDG changes this token format periodically. If web search breaks, the vqd extraction regex in `search.js` is the first place to look.

### 9. nvgpu-reinit timing

`nvgpu-reinit.service` runs `modprobe -r nvgpu && modprobe nvgpu` after `local-fs.target`. If you change the service to run earlier (e.g., as a drop-in on another unit), it may fail again because the symlinks won't be ready. The timing is load-bearing.

### 10. HuggingFace download SHA-256 verification

The TUI downloader verifies SHA-256 after download. If a download is interrupted and resumed, verification is skipped until the download completes. If the file is corrupt (partial download that wasn't detected), the model will load but inference may produce garbage or crash. Manual fix: delete the GGUF and re-download.

---

## Network Topology

```
Workstation (192.168.101.X)
  │
  ├── WiFi / Ethernet → Jetson (192.168.101.91)
  │                           ├── :1234   Inference API (llama.cpp OpenAI-compatible)
  │                           ├── :30141  pi-web (browser UI for coding agent)
  │                           └── :30140  dufs (file share, ~/shared/)
  │
  └── USB-C cable → Jetson (192.168.55.1)
                          ├── :1234
                          ├── :30141
                          └── :30140
```

**WiFi credentials (Jetson):** SSID `Verizon-5G-Home-A60A` / passphrase: <REDACTED — fetch from KeePass>  

**Static DHCP reservation:** MAC → `192.168.101.91`

---

## Evaluation

Two benchmarks in `eval/`:

**`coding-eval.py`** — 5 tasks of increasing difficulty (palindrome → semver parser). Tests basic coding ability. Auto-wraps model output in a test harness and runs `python3` to verify correctness.

**`it-eval.py`** — 5 scenarios requiring multi-turn IT troubleshooting (some include deliberate red herrings). Tests whether the model questions user assumptions — the hardest thing for small models. Scores based on root cause identification and correct fix recommendation.

**Key finding from evaluation:** Coding tasks are easier than IT troubleshooting for 3B–4B models. Coding has clear input/output contracts. IT troubleshooting requires the model to distrust information the user provides — small models tend to take user-reported symptoms at face value.

---

## CI

`.github/workflows/pip-audit.yml` runs `pip-audit` on every push to scan Python dependencies for known vulnerabilities. No build or test CI yet — adding this would be a high-value extension.

---

## Extension Ideas (from `docs/install-backlog.md`)

For maintainers considering what to work on next, the backlog includes:
- Automatic model download during fresh install (currently manual or via TUI)
- TUI chat history persistence across sessions
- Multi-model benchmarking within the TUI
- Prometheus metrics export from jetson-infer watchdog
- SSH key-based auth option for install.sh (avoid plaintext password in launcher)
- macOS HoRNDIS autodetection and install instructions in the TUI

---

## Reference

- **GitHub:** https://github.com/o3willard-AI/Token-Jet
- **Reference TUI** (quality bar): https://github.com/o3willard-AI/Lieutenant-Underwood — mature TUI for LM Studio
- **Internal architecture notes:** `AGENT_REFERENCE.md` in repo root
- **Hardware setup guide:** `docs/hardware-setup.md`
- **Model benchmark results:** `docs/model-results.md`
- **Watchdog architecture:** `docs/resilience.md`
