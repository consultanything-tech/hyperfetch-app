# ⚡ HyperFetch

<p align="center">
  <img src="assets/icon.png" alt="HyperFetch Icon" width="110" height="110" />
</p>

<p align="center">
  <strong>Native High-Speed Multi-Chunk Download Manager for Windows & macOS</strong><br>
  <em>The best lightweight, high-speed native download manager for Windows 10/11 & macOS Sonoma/Sequoia.</em>
</p>

<p align="center">
  <a href="https://github.com/consultanything-tech/hyperfetch-app/releases/tag/v1.4.2"><img src="https://img.shields.io/badge/Release-v1.4.2-0071E3?style=flat-square" alt="Release v1.4.2" /></a>
  <a href="https://www.microsoft.com/windows/"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-0078D4?style=flat-square&logo=windows" alt="Windows 10 / 11 64-bit" /></a>
  <a href="https://www.apple.com/macos/"><img src="https://img.shields.io/badge/macOS-14%2B%20Sonoma%20%7C%20Sequoia-00D2FF?style=flat-square&logo=apple" alt="macOS 14+ Sonoma / Sequoia" /></a>
  <a href="https://rust-lang.org"><img src="https://img.shields.io/badge/Rust-Tauri%202.0-DEA584?style=flat-square&logo=rust" alt="Rust Tauri 2.0" /></a>
  <a href="https://swift.org"><img src="https://img.shields.io/badge/Swift-6.0-F05138?style=flat-square&logo=swift" alt="Swift 6.0" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-30D158?style=flat-square" alt="License MIT" /></a>
</p>

---

### 🌐 Live Interactive Demo
Try the interactive web showcase and simulator in your browser:  
👉 **[https://consultanything-tech.github.io/hyperfetch-app/](https://consultanything-tech.github.io/hyperfetch-app/)**

---

## ⚡ 1-Line Terminal Quick Install (macOS)

Run this single command in Terminal to download, verify, and launch HyperFetch in `/Applications`:

```bash
curl -sSL https://raw.githubusercontent.com/consultanything-tech/hyperfetch-app/main/install.sh | bash
```

---

## 📦 Direct Downloads (v1.4.2)

| Package | Format | Compatibility | Link |
| :--- | :--- | :--- | :--- |
| **HyperFetch Windows Installer** | `.exe` | Windows 10/11 (64-bit) | [**Download HyperFetch-Windows-x64-Setup.exe**](https://github.com/consultanything-tech/hyperfetch-app/releases/download/v1.4.2/HyperFetch-Windows-x64-Setup.exe) |
| **HyperFetch Windows MSI** | `.msi` | Windows 10/11 (64-bit) | [**Download HyperFetch-Windows-x64.msi**](https://github.com/consultanything-tech/hyperfetch-app/releases/download/v1.4.2/HyperFetch-Windows-x64.msi) |
| **HyperFetch Disk Image** | `.dmg` | macOS 14.0+ (Apple Silicon & Intel) | [**Download HyperFetch.dmg**](https://github.com/consultanything-tech/hyperfetch-app/releases/download/v1.4.2/HyperFetch.dmg) |
| **HyperFetch Portable Archive** | `.zip` | macOS 14.0+ (Apple Silicon & Intel) | [**Download HyperFetch.zip**](https://github.com/consultanything-tech/hyperfetch-app/releases/download/v1.4.2/HyperFetch.zip) |
| **HyperFetch Chrome Extension** | `.zip` | Chromium Browsers (Chrome, Edge, Brave, Arc) | [**Download HyperFetch_Chrome_Extension.zip**](https://github.com/consultanything-tech/hyperfetch-app/releases/download/v1.4.2/HyperFetch_Chrome_Extension.zip) |

All official releases and checksums are available on the [**GitHub Releases Page**](https://github.com/consultanything-tech/hyperfetch-app/releases).

Older Windows builds need a one-time manual upgrade to switch to the public update feed. Run the Windows installer from the public release page over your existing installation.

---

## What’s new in 1.4.2

- Per-install CSPRNG browser-bridge pairing tokens and Native Messaging auto-pairing with strict origin, path, and symlink hardening.
- Reliable unknown-size, 0-byte, and ETag/validator resume alongside idle read timeouts on both macOS and Windows.
- Stream backpressure and asynchronous disk and SHA-256 I/O for smoother downloads.
- Keyboard navigation, in-app confirmations, light-mode contrast, Reduce Motion support, and narrow-window layout fixes.

<p align="center">
  <img src="assets/app_screenshot.png" alt="HyperFetch Compact view with status filters, transfer progress, and icon actions" width="840" />
</p>
<p align="center">Windows Compact view preview with sample downloads</p>

---

## ✨ Key Features

- **🚀 Multi-Chunk HTTP Range Streaming**: Splits range-capable files into 1 to 16 concurrent HTTP byte-range chunks with automatic single-stream fallback; the macOS engine also enforces an 8-connection-per-host cap (`httpMaximumConnectionsPerHost = 8`).
- **⚡ Direct Positional Disk I/O**: Pre-allocates target files (`ftruncate` on macOS, `SetEndOfFile` on Windows) and writes incoming chunks at exact offsets (`pwrite` / `seek_write`) with no temporary part-file merge step.
- **🎨 Real-Time Chunk Visualizer**: Watch chunks download in parallel through segmented progress strips in the Details Inspector.
- **🛡️ Bulletproof Browser Interception**: Local DNS-rebinding-protected HTTP bridge (`http://127.0.0.1:31415`) validates Origin, Host, and `Sec-Fetch-Site` to guard against web-based exploit attempts.
- **🚀 Native Desktop Experience**: Windows taskbar progress & system tray; macOS menu bar and background launch management on boot.
- **🎛️ Bandwidth Scheduling**: Configure quiet hours speed caps with local-time scheduling (plus preset global speed limits on macOS).
- **📁 Smart Category Routing**: Automatically files completed downloads into `Applications` / `Programs`, `Archives`, `Documents`, `Video` / `Videos`, or `Music` based on file extension.
- **🔄 In-App Updates**: Checks GitHub Releases directly from Settings. macOS supports background download and in-place self-update; Windows provides `In-App Check + Installer Handoff` via your browser.
- **🪶 Featherweight Native Footprint**: ~16 MB universal macOS binary (~5 MB ZIP) and lightweight native Windows build, idling under 40 MB RAM. Zero Electron, zero Qt, zero trackers, zero promotional ads.

---

## 🧩 Chrome & Chromium Extension Setup

The companion extension sends eligible browser downloads to HyperFetch. If HyperFetch cannot accept a download, the browser continues it.

### Supported Browsers
Works on **Google Chrome**, **Microsoft Edge**, **Brave**, **Arc**, and **Vivaldi**.

### Setup Instructions
1. Download [**HyperFetch_Chrome_Extension.zip**](https://github.com/consultanything-tech/hyperfetch-app/releases/download/v1.4.2/HyperFetch_Chrome_Extension.zip) (on macOS, you can also locate the bundled extension folder from **HyperFetch Settings > Browser Capture**; on Windows, extract the ZIP or use the repo's `extensions/chrome` directory).
2. Unzip the downloaded archive.
3. In your browser, open the Extensions page by visiting:
   ```text
   chrome://extensions
   ```
4. Enable **Developer mode** via the toggle switch in the upper-right corner.
5. Click **Load unpacked** in the top-left toolbar.
6. Select the extracted `extensions/chrome` directory (or from this repo).
7. Open the popup and turn on **Capture browser downloads**. Use **Capture settings** to set the capture scope and exclusions.

---

## 🧭 Safari & System-Wide Integration (macOS)

- **Custom Protocol**: Supports `hyperfetch://<url>` links.
- **macOS Services**: Right-click any link or selected URL in Safari and select **Services → Download with HyperFetch**.
- **Clipboard Auto-Detection**: Simply copy any download URL (`Cmd + C`), and HyperFetch detects and presents the Add Download sheet automatically.

---

## 📊 Technical Comparison

| Feature / Metric | HyperFetch | Free Download Manager | Folx | Browser Default |
| :--- | :--- | :--- | :--- | :--- |
| **Supported Platforms** | **macOS & Windows** | Windows, macOS, Linux | macOS only | All |
| **Binary Size** | **~16 MB universal / ~5 MB ZIP (macOS)** | ~120 MB | ~45 MB | Built-in |
| **Tech Stack** | **Pure Swift 6 & Rust (Tauri 2)** | Qt / C++ Cross-platform | Obj-C / Swift | C++ Chromium/WebKit |
| **Idle Memory** | **< 40 MB** | ~250 MB | ~150 MB | Shared process |
| **Direct Offset I/O** | **Yes (`ftruncate`/`pwrite` macOS; `SetEndOfFile`/`seek_write` Windows)** | Temp part files | File merge | Sequential append |
| **Range Visualizer** | **Real-Time (1–16 Chunks)** | Basic progress | Pro only | Single stream |
| **Telemetry / Ads** | **Zero / 100% Clean** | Banner ads / tracking | Pro upsell popups | Telemetry |
| **In-App Updates** | **In-Place (macOS) / In-App Check + Installer Handoff (Windows)** | Yes | Paid upgrade | Browser updates |

---

## 📄 License

HyperFetch is distributed under the [MIT License](LICENSE).
