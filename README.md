<div align="center">
  <img src="public/icon.png" alt="Argus Logo" width="110" />
  <h1>ARGUS // Quantum Video Compression Engine</h1>
  <p>
    <strong>100% Local, Air-Gapped, Hardware-Accelerated Video Compressor for Windows</strong><br />
    <em>Shrink 1080p &amp; 4K videos by up to <strong>75%–97%</strong> with crisp, artifact-free visual quality.</em>
  </p>
</div>

---

## What Is Argus?

**Argus** is a standalone native Windows desktop application and headless CLI tool built in **Rust** with an embedded **WebView2** cyberpunk HUD and a **static FFmpeg / NVIDIA NVENC** pipeline.

Unlike cloud compressors that impose upload limits, throttle speeds, or compromise privacy, Argus runs **100% locally on your machine** with zero external runtime dependencies. Using **adaptive Bits-Per-Pixel (BPP) allocation**, **Lanczos scaling**, and **NVIDIA Pascal NVENC hardware multipass rate control** (with automatic CPU `libx265` / `libx264` / `AV1` fallback), Argus achieves **up to 75%+ file size reduction without perceptual quality loss** — and up to **95%–97%** when targeting extreme micro-payloads for Discord or WhatsApp.

---

## Feature Walkthroughs (Full HD 1080p)

### 1. Compress Videos Up to 75% Without Losing Quality

Drop any video into the **Ingestion Zone** (or load a direct disk path), pick **Neural Compact (~75% Space Cut)** or dial in an exact target MB with the **Target Bitstream Output** slider, and click **`START COMPRESSION`**. Argus encodes at **5x–7x realtime** on NVENC with live progress telemetry and opens a side-by-side Result Deck when finished.

<video src="assets/videos/argus-single-compression.mp4" controls autoplay loop muted playsinline width="100%"></video>

> **Direct Video:** [Watch `argus-single-compression.mp4` (1920×1080 FHD · 2.1 MB)](assets/videos/argus-single-compression.mp4)

---

### 2. Batch Compression Matrix

Switch to the **`BATCH MATRIX`** tab (or click **`BATCH SELECTION`** / **`INGEST FOLDER`**) to queue dozens of videos or an entire folder at once. Configure unified **Basic** or **Pro Advanced** compression settings across the entire queue, choose a destination folder, and monitor per-file and total batch progress in real time.

<video src="assets/videos/argus-batch-compression.mp4" controls autoplay loop muted playsinline width="100%"></video>

> **Direct Video:** [Watch `argus-batch-compression.mp4` (1920×1080 FHD · 1.3 MB)](assets/videos/argus-batch-compression.mp4)

---

### 3. Pro Bitstream Matrix, Dual-Mode CLI & Custom Installer

Unlock granular encoding control in **`PRO BITSTREAM MATRIX`**, automate workflows with the **Headless CLI**, iterate instantly with **`CHANGE VIDEO`** and **`RECOMPRESS / TWEAK SETTINGS`**, and deploy cleanly via the custom Rust **`ArgusInstaller.exe`** (complete with a self-relocating zero-leftover uninstaller).

<video src="assets/videos/argus-pro-features.mp4" controls autoplay loop muted playsinline width="100%"></video>

> **Direct Video:** [Watch `argus-pro-features.mp4` (1920×1080 FHD · 1.4 MB)](assets/videos/argus-pro-features.mp4)

---

## Complete Feature Set

| Category | Capabilities |
| :--- | :--- |
| **Basic Compression** | 4 calibrated presets (**Quantum Void** ~97% cut, **Neural Compact** ~75% cut, **Studio Optimal** ~50% cut, **Master Fidelity** near-lossless), exact MB target slider & input, and one-click platform chips (**Extreme Void 3 MB**, **Discord 8 MB**, **WhatsApp 16 MB**, **Web 25 MB**, **Full HD 50 MB**). |
| **Pro Bitstream Matrix** | Multi-codec selector (`hevc_nvenc`, `h264_nvenc`, `libx265`, `libx264`, `AV1`), 4 rate-control strategies (**Target Quality CRF 18–40**, **Exact Size Limit MB**, **Target Resolution**, **Max Bitrate kbps**), encoder speed presets, **Auto Smart-Scale** / 1080p / 720p / 480p, audio bitrate control (`128k`, `96k`, `64k`, `MUTE`), **Precision Trimming** (`Start — End`), **NVIDIA Pascal Multipass Rate Control**, and **Legacy Device Compatibility**. |
| **Batch Processing Matrix** | Drag-and-drop multiple files or entire folders, live queue metrics (**Queue Count**, **Total Input Size**, **Projected Output**), full setting parity with Single-Video Basic & Pro modes, custom output destination picker, abortable queue, and one-click destination folder reveal. |
| **Result & Workflow Deck** | Before/after size & percentage savings cards, in-app hologram video preview, zero-latency **`OPEN IN MEDIA PLAYER`**, **`SHOW IN FILE EXPLORER`**, **`RECOMPRESS / TWEAK SETTINGS`**, and **`CHANGE VIDEO`**. |
| **Custom Installer & Purge** | Single-binary [ArgusInstaller.exe](ArgusInstaller.exe) ([ArgusSetup.exe](ArgusSetup.exe)) with React/WebView2 HUD, per-user `%LOCALAPPDATA%\Programs\Argus` install (no UAC needed), and self-relocating uninstaller that removes 100% of files and caches. |
| **100% Private & Offline** | All probing, scaling, and encoding happen locally. No telemetry, no file-size caps, no internet required. |

---

## Quick Start

### Option A: Install via Native Setup (Recommended)
Run [ArgusInstaller.exe](ArgusInstaller.exe) (or [ArgusSetup.exe](ArgusSetup.exe)) to install Argus with Desktop/Start Menu shortcuts and Windows Installed Apps integration.

### Option B: Portable Desktop GUI
Double-click [Argus.exe](Argus.exe) or run [Argus_GUI.bat](Argus_GUI.bat):
```cmd
Argus.exe
```

### Option C: Headless CLI Mode
```cmd
# Compress a 1080p video down to ~25 MB (75% reduction on a 100 MB source)
Argus.exe gameplay_1080p.mp4 -t 25 -c h265 -o gameplay_compressed.mp4

# Compress down to an exact 3 MB Discord/WhatsApp payload
Argus.exe my_video.mp4 -t 3 -o my_compressed_video.mp4

# Compress using a balanced preset
Argus.exe my_video.mp4 -p auto_balanced

# Compress to 720p H.265 with muted audio
Argus.exe input.mp4 -t 5 -r 720p --mute
```

#### CLI Flags
| Flag | Description | Default |
| :--- | :--- | :--- |
| `-t, --target-size <MB>` | Target output file size in megabytes (`3`, `8`, `16`, `25`, etc.) | None (uses preset) |
| `-p, --preset <NAME>` | Compression preset: `auto_high`, `auto_balanced`, `auto_low` | `auto_balanced` |
| `-c, --codec <CODEC>` | Video codec: `h265` (NVENC default), `h264`, `av1` | `h265` |
| `-r, --resolution <RES>` | Target resolution: `auto`, `1080p`, `720p`, `480p`, `source` | `auto` |
| `-o, --output <PATH>` | Output destination file path | `<input>_compressed.mp4` |
| `--mute` | Strip audio stream completely | `false` |
| `--audio-bitrate <KBPS>` | Audio bitrate in kbps (`64`, `96`, `128`) | Auto (`64–128k`) |

---

## Verified Benchmark (NVIDIA GeForce GTX 1050)

| Metric | Source Input | Compressed with Argus |
| :--- | :--- | :--- |
| **Resolution** | 1920×1080 (1080p) | 854×480 (Smart Lanczos) |
| **Video Codec** | H.264 (`libx264`) | HEVC / H.265 (`hevc_nvenc`) |
| **Audio Codec** | AAC @ 144 kbps | AAC @ 64 kbps |
| **File Size** | **42.93 MB** | **3.02 MB** |
| **Reduction** | Baseline | **-93.0% (~40 MB saved)** |
| **Encoding Speed** | — | **4.97x realtime (149.0 FPS)** |
| **Encoding Time** | — | **3.1 seconds** |

---

## Repository Structure

```text
1.Videocompressor/
├── Argus.exe                     # Standalone compiled application binary (Rust)
├── ArgusInstaller.exe            # Standalone native installer & uninstaller
├── ArgusSetup.exe                # Setup alias binary
├── assets/videos/                # Full HD (1920x1080) README walkthrough videos
├── bin/                          # Self-contained FFmpeg/FFprobe binaries & codecs
├── public/                       # Application icons & brand assets
├── videocompress_app/            # Core Rust desktop + CLI crate (engine, probe, calculator, UI)
├── installer/                    # Native Rust installer & self-relocating uninstaller crate
├── Prometheus installer/         # React + Vite + Three.js installer HUD frontend
├── installer.md                  # Custom installer architecture & engineering guide
└── README.md                     # Project overview & feature walkthroughs
```
