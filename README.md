# Aliasist Files Abductor Suite

I built Files Abductor to make grabbing video, audio, and files from the web quick and painless. It works with YouTube, direct links, and most media sites, wrapped up in a fun retro alien theme.

This repository holds both desktop versions I've built: the newer **Rust + Tauri** app and the original **Electron** app.

```
aliasist-files-abductor/
├── abductor-tauri/       # Rust + Tauri build (v3.0.0, recommended)
├── abductor-electron/    # Original Electron build (v2.7.0)
└── README.md
```

## Screenshots

### 1. Retro cow abduction splash screen
The opening sequence: a UFO drops down, charges up a tractor beam, and beams up a cow while the engine spins up.

<p align="center">
  <img src="docs/images/abductor-cow-splash.png" alt="UFO Cow Abduction Splash Screen" width="720" style="border-radius:12px;">
</p>

### 2. Rust + Tauri app (`abductor-tauri`)
The current build. Small download (~15 MB), opens almost instantly, and uses very little memory.

<p align="center">
  <img src="docs/images/tauri-main.png" alt="Tauri Main UI" width="720" style="border-radius:12px;">
</p>

### 3. Original Electron app (`abductor-electron`)
The first version with the original joke bank and layout.

<p align="center">
  <img src="docs/images/electron-main.png" alt="Electron Main UI" width="720" style="border-radius:12px;">
</p>

## Comparison

| Feature | `abductor-tauri` (v3.0.0) | `abductor-electron` (v2.7.0) |
| :--- | :---: | :---: |
| **Core Runtime** | Rust + Tauri v2 | Node.js + Electron |
| **Installer Size** | ~15 MB | ~90 MB |
| **RAM Usage** | ~35 MB | ~180 MB |
| **Startup** | Under 200 ms | ~1.5s |
| **Bundled Binaries** | Bundled (`yt-dlp` + `ffmpeg`) | Requires host tools |
| **Anti-Bot Handling** | Chrome impersonation | Patched impersonation flags |
| **Platforms** | Linux, Windows, macOS | Linux, Windows, macOS |

## Getting started

### Option 1: Running `abductor-tauri` (Rust + Tauri) (Recommended)

#### Prerequisites
- Node.js (v18+)
- Rust toolchain (`cargo` and `rustc`):
  ```bash
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  ```
- Linux system libraries (Debian/Ubuntu):
  ```bash
  sudo apt update && sudo apt install -y libwebkit2gtk-4.1-dev build-essential curl wget file libssl-dev libayatana-appindicator3-dev librsvg2-dev
  ```

#### Development
```bash
cd abductor-tauri
npm install
npm run tauri dev
```

#### Building release packages
To build packages with bundled `yt-dlp` and `ffmpeg` binaries:

```bash
cd abductor-tauri
chmod +x scripts/fetch-binaries.sh
./scripts/fetch-binaries.sh
npm run tauri build
```
Installers will be in `src-tauri/target/release/bundle/`.

---

### Option 2: Running `abductor-electron` (Original Electron)

#### Development
```bash
cd abductor-electron
npm install
npm run dev
```

## How it works

### Bypassing bot blocks
A lot of video sites block generic download scripts with 403 Forbidden errors. Files Abductor runs `yt-dlp` with browser impersonation:
```bash
yt-dlp --impersonate chrome --extractor-args "generic:impersonate" <URL>
```
This matches real Chrome TLS signatures so requests go through cleanly.

### Handling silent clips
Stock video sites often have video without an audio track, which can cause some downloaders to fail. Files Abductor uses a fallback format chain:
```text
bestvideo*[vcodec^=avc1]+bestaudio[acodec^=mp4a]/bestvideo*[vcodec^=avc1]+bestaudio[ext=m4a]/bestvideo*+bestaudio/bestvideo*/best
```
This keeps silent clips and full multi-track videos downloading without crashing.

## Downloads and Releases

Pre-built binaries are on the GitHub Releases page:

- **Linux**: `.deb`, `.rpm`, `.AppImage`
- **Windows**: `.exe` installer or standalone
- **macOS**: `.dmg`

👉 [Download the latest release](https://github.com/aliasist/aliasist-files-abductor/releases)

## License

Licensed under the MIT License. See [LICENSE](LICENSE).

## Contact

[aliasist.com](https://www.aliasist.com) | dev@aliasist.com
