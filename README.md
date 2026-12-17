<div align="center">

<img src="assets/zappedllms-logo.png" alt="zappedLLMs Logo" width="112" height="112" />

# zappedLLMs

**Hardware-Aware Abliterated Model Discovery · Inline `myLLMguard` Security Vetting · Engine-Native Installer · Local Streaming Chat Workbench**

[![License: MIT](https://img.shields.io/badge/License-MIT-10b981.svg)](LICENSE)
[![Release](https://img.shields.io/badge/Release-v0.3.2-d97706.svg)](https://github.com/sjanizacorp/zappedLLMs/releases/tag/v0.3.2)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Linux%20%7C%20Windows-0891b2.svg)](#download--install)
[![Security](https://img.shields.io/badge/Security-Inline%20myLLMguard-ef4444.svg)](#inline-myllmguard-security-gate)
[![100% Local](https://img.shields.io/badge/Runtime-100%25%20Local%20%C2%B7%20Zero%20Cloud%20Lock--in-141518.svg)](#what-is-zappedllms)

*Find the latest abliterated open-weight models across the internet, rank them automatically for your exact machine, scan them statically for supply-chain threats before they ever touch your runtime, install them straight into your local engine, and chat with them locally — all from one clean desktop studio.*

**Author:** Shahryar Jahangir · **Company:** [Aniza Inc.](https://www.aniza.com)

<a href="https://www.aniza.com"><img src="assets/aniza-badge.png" alt="Aniza Inc." height="36" /></a>

</div>

---

## What Is zappedLLMs?

Hunting for local **abliterated** (refusal-neutralized) open-weight models usually means juggling four disconnected workflows: digging through scattered Hugging Face repos and community registries, guessing which quantization will actually fit your RAM or VRAM without swapping to a crawl, hoping a community checkpoint isn't hiding a poisoned chat template or pickle exploit, and manually wiring files into Ollama, LM Studio, `llama.cpp`, or Apple MLX.

**zappedLLMs** brings the entire workflow into one clean, local-first desktop workbench:

```mermaid
flowchart LR
    A["1. Profile Hardware & Engine<br/>(CPU · GPU/Unified RAM · Disk · Ollama/LM Studio/MLX)"] --> B["2. Discover & Rank Archives<br/>(Daily Auto-Sync · Best Fit First · tok/s & Headroom)"]
    B --> C["3. Inline myLLMguard Gate<br/>(Zero-Execution Static Scan · Quarantine & Remediate)"]
    C --> D["4. Engine-Native Install<br/>(SHA-256 Verify · Stage 2 Scan · Target Engine Folder)"]
    D --> E["5. Local Streaming Chat<br/>(Multi-Session · Compare Mode · Live tok/s Telemetry)"]
```

---

## Visual Tour

### 1. Hardware-Ranked Discovery & Inline `myLLMguard` Badges
Browse abliterated checkpoints aggregated across Hugging Face hubs, Ollama community registries, ModelScope mirrors, and MLX/GGUF indexes. Every row is ranked automatically by **Best Fit for My Machine**, showing fit tier (`Optimal`, `Great`, `Tight`, `Partial Offload`, `Too Large`), recommended quantization, estimated memory footprint, estimated `tok/s`, freshness, and live **`myLLMguard` PASS / WARN / FAIL** verdicts.

![zappedLLMs Discover Catalog](assets/discover-light.png)

---

### 2. Inline `myLLMguard` Threat Inspector & One-Click Remediation
Every model is screened statically — **without ever executing weights, Python scripts, or Jinja2 templates** — across all 7 local-LLM supply-chain threat domains. Click any flagged badge to inspect exact rule IDs (`MLG-*`), CWE & OWASP LLM mappings, invisible Unicode Tag-block smuggling payloads, and static pickle opcode disassemblies. Quarantine risky artifacts or run **One-Click Safe Remediation** (with automatic `.bak` backup and post-fix re-scan).

![zappedLLMs myLLMguard Threat Inspector](assets/security-inspector.png)

---

### 3. Engine-Aware Download Queue & Unified Local Library
Install verified models directly into your active local engine's native directory structure (Ollama, LM Studio, `llama.cpp`, Apple MLX, Jan, GPT4All, KoboldCpp, vLLM, or a Custom Folder). Every transfer runs through a 5-stage pipeline (**Download → SHA-256 → Stage 2 `myLLMguard` Scan → Engine Install → Ready**) and merges seamlessly with your pre-existing local models (protected as `Host Library`).

![zappedLLMs Downloads & Installed Local Library](assets/downloads-library.png)

---

### 4. Local Streaming Chat & Side-by-Side Compare Mode
Jump straight from your installed library into a dedicated multi-session chat workbench connected to your running local engine. Stream responses in real time with `tok/s` and TTFT telemetry, Markdown + copyable code blocks, collapsible `<think>` reasoning blocks, 5 system prompt presets, 7 inference sliders with live `num_ctx` memory-overflow warnings, and **Side-by-Side Compare Mode** to test two models simultaneously.

![zappedLLMs Chat Compare Mode](assets/chat-compare.png)

---

### 5. Live Hardware & Local Engine Profiler (Daylight & Obsidian Dark Themes)
Inspect your machine's real CPU, GPU/Unified Memory, Safe LLM Memory Budget, disk headroom, and detected local inference engines — or use the built-in **Hardware Simulator** to preview how models rank on different hardware tiers. Switch seamlessly between **Daylight Precision** and **Obsidian Studio** dark mode.

![zappedLLMs System & Engine Profiler (Obsidian Dark)](assets/system-dark.png)

---

## What's New in `v0.3.2`

- **Upgraded to `myLLMguard v0.2.10` Engine:**
  - **Native Pre-Download Hugging Face Hub Scanning (`hf://org/repo`):** Inspect any remote Hugging Face repository before downloading multi-GB weights — fetches configs, chat templates, Python scripts, and READMEs, peeks `.gguf` & `.safetensors` headers via 256 KiB HTTP `Range` requests, flags legacy pickle `.bin`/`.pt` weights, and displays the **Live Security Checks** log inline.
  - **Local Model Store Auto-Discovery & One-Click Scan Chips:** Automatically detects `~/.ollama/models`, `~/.cache/huggingface/hub`, and LM Studio stores in the Security tab, resolving Ollama `sha256-...` blobs back to human-readable model names with built-in content-addressed blob mutation protection.
  - **Hardened Static Scanners:** Pickle VM stack/memo simulation + safe ML allowlist, Jinja2 anti-obfuscation (`|attr(...)`, hex/Unicode/reverse bypass detection), and `<10 ms` report finalization.
- **Bundled TLS CA Roots (`certifi`)** for reliable macOS standalone `.app` HTTPS scanning and archive syncing.
- **Resumable HF LFS Downloads + Native `ollama create`**, **Live VRAM Monitor (`ollama ps`) + One-Click Unload**, and **Persistent OS Services** (`install.sh --installdir` with macOS `LaunchAgent` / Linux `systemd --user` + automatic macOS quarantine clearing, `status`, and `uninstall`).

---

## Key Capabilities

| Capability | What You Get |
| :--- | :--- |
| **Multi-Archive Discovery & Daily Sync** | Aggregates abliterated releases across Hugging Face, Ollama Community, ModelScope, and MLX/GGUF mirrors. Includes an automated **Daily Source Discovery Scheduler** with a "What's New" digest, candidate source approval, and custom archive URLs. |
| **Hardware-Fit Ranking Engine** | Profiles your CPU, GPU/VRAM or Apple Silicon Unified Memory, available RAM, and disk space to compute a **Safe LLM Memory Budget**, auto-select the best quantization, estimate `tok/s`, and warn you before context length overflows memory. |
| **Inline `myLLMguard` Security Gate** | Static, zero-execution detection of Jinja2 SSTI & invisible Unicode prompt smuggling, pickle RCE gadgets, `trust_remote_code` / `auto_map` scripts, poisoned Ollama `Modelfile`s, and unsafe adapters. Supports `Strict Production`, `Balanced Local Dev`, and `Audit Only` policies, Quarantine Vault, One-Click Remediation, and **SARIF 2.1.0 / JSON / Markdown** report exports. |
| **Multi-Engine Native Installer** | Auto-detects **Ollama**, **LM Studio**, **`llama.cpp`**, **Apple MLX**, **Jan**, **GPT4All**, **KoboldCpp**, **vLLM**, and **LocalAI**, checks free disk space before downloading, verifies SHA-256 checksums, re-scans post-download, and installs straight into the engine's directory. |
| **Multi-Session & Compare Chat** | Dedicated chat tab with persistent sessions, live Ollama / OpenAI-compatible SSE streaming, mid-stream Stop control, side-by-side model comparison, parameter tuning, and Markdown/JSON conversation export. |

---

## Download & Install

Download the latest user distribution for your operating system from **[GitHub Releases (`v0.3.2`)](https://github.com/sjanizacorp/zappedLLMs/releases/tag/v0.3.2)**:

| Platform | Package | Requirements |
| :--- | :--- | :--- |
| **macOS (Apple Silicon)** | [`zappedLLMs-0.3.2-macOS-arm64.dmg`](https://github.com/sjanizacorp/zappedLLMs/releases/download/v0.3.2/zappedLLMs-0.3.2-macOS-arm64.dmg) *(or [`.zip`](https://github.com/sjanizacorp/zappedLLMs/releases/download/v0.3.2/zappedLLMs-0.3.2-macOS-arm64.zip))* | Standalone native `.app` — no Python required |
| **Linux** | [`zappedLLMs-0.3.2-linux-user.tar.gz`](https://github.com/sjanizacorp/zappedLLMs/releases/download/v0.3.2/zappedLLMs-0.3.2-linux-user.tar.gz) | Python 3.9+ |
| **Windows** | [`zappedLLMs-0.3.2-windows-user.zip`](https://github.com/sjanizacorp/zappedLLMs/releases/download/v0.3.2/zappedLLMs-0.3.2-windows-user.zip) | Python 3.9+ |
| **Checksums** | [`SHA256SUMS.txt`](https://github.com/sjanizacorp/zappedLLMs/releases/download/v0.3.2/SHA256SUMS.txt) | Verify download integrity |

### macOS
1. Download **`zappedLLMs-0.3.2-macOS-arm64.dmg`** (or **`.zip`**).
2. Either drag **`zappedLLMs.app`** into Applications, **or** use the included lifecycle scripts to install, clear the download quarantine flag, and start the background service automatically:
```bash
# Install (prompts for destination folder if --installdir is omitted) and start background daemon
./install.sh --installdir ~/Applications/zappedLLMs

# Check service & Ollama daemon status
~/Applications/zappedLLMs/status.sh

# Cleanly stop daemons and uninstall
~/Applications/zappedLLMs/uninstall.sh
```

> **macOS Gatekeeper Note (Unsigned Open-Source Build):** Because this community build is not notarized with a paid Apple Developer ID yet, macOS may show *"Apple could not verify zappedLLMs.app is free of malware"* on first launch. To allow it:
> - **Option A (Terminal — fastest):**
>   ```bash
>   xattr -dr com.apple.quarantine /Applications/zappedLLMs.app
>   ```
> - **Option B (System Settings):** Click **Done** on the popup → open **System Settings → Privacy & Security** → scroll to Security → click **Open Anyway** next to `zappedLLMs.app`.

### Linux
```bash
tar -xzf zappedLLMs-0.3.2-linux-user.tar.gz
cd zappedLLMs-0.3.2-linux

# Install (prompts for destination folder if --installdir is omitted) and start background daemon
./install.sh --installdir ~/.local/share/zappedLLMs

# Check status or uninstall anytime
~/.local/share/zappedLLMs/status.sh
~/.local/share/zappedLLMs/uninstall.sh
```

### Windows
1. Extract **`zappedLLMs-0.3.2-windows-user.zip`**.
2. Run the included lifecycle scripts (prompts for destination folder if `--installdir` is omitted) and starts background services automatically:
```bat
install.bat --installdir "%LOCALAPPDATA%\zappedLLMs"
"%LOCALAPPDATA%\zappedLLMs\status.bat"
"%LOCALAPPDATA%\zappedLLMs\uninstall.bat"
```
*(Or double-click **`zappedLLMs.vbs`** for a direct native window launch.)*

### Verify Download Checksums (Optional)
```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt
```

---

## How to Use zappedLLMs (Quick Walkthrough)

1. **Check Your Machine (`System` tab):** On launch, zappedLLMs automatically detects your CPU, GPU/Unified Memory, disk space, and installed local inference engines (such as Ollama or LM Studio). Pick your preferred Active Target Engine or override its model directory if needed.
2. **Discover Hardware-Matched Models (`Discover` tab):** Browse the catalog sorted automatically by **Best Fit for My Machine**. Click any model to open the Detail Drawer, experiment with quantizations (`IQ4_XS` through `FP16` / `MLX`), and drag the Context Window slider to preview RAM usage and estimated `tok/s`.
3. **Stay Safe with `myLLMguard` (`Security` tab):** Review inline `PASS` / `WARN` / `FAIL` verdicts before downloading. Under **Strict Production** policy, malicious models are hard-blocked. Click any flagged model to inspect findings, quarantine artifacts, run **One-Click Safe Remediation**, or export SARIF/JSON/Markdown reports.
4. **Download & Install (`Downloads` tab):** Click **Install** on any verified model. zappedLLMs checks disk space, streams the download, verifies SHA-256, runs a Stage 2 post-download `myLLMguard` scan, and installs directly into your active engine's folder.
5. **Chat & Compare (`Chat` tab):** Click **Open in Chat** on any installed model (including your existing local Ollama models). Tune temperature, top-p, system prompt presets, and context window — or toggle **Compare Mode** to stream two local models side-by-side.

---

## Author, License & Disclaimer

- **Author:** Shahryar Jahangir
- **Company:** Aniza Inc.
- **License:** [MIT License](LICENSE)

> **Disclaimer (No Warranty / No Liability):**
> `zappedLLMs` is free to use under the MIT License and is provided **"AS IS"**, without warranty, guarantee, or condition of any kind, express or implied—including but not limited to merchantability, fitness for a particular purpose, or complete detection of all security threats. Static analysis via `myLLMguard` significantly reduces risk but cannot guarantee that an untrusted third-party model artifact is completely safe. Users are solely responsible for how they download, inspect, and use local AI models. In no event shall **Shahryar Jahangir** or **Aniza Inc.** be held liable for any claim, damages, data loss, or other liability arising from the use of this software.
