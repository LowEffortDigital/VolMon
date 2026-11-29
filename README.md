# VolMon v2.5.0 (`VM`) — Rust + Tauri v2 Native Suite

**Rust + Tauri v2 APFS Volume Analyzer, Top 50 Folder Sunburst, External Offload, Archive & Git Worktree Suite — by [Low Effort Digital](https://loweffort.digital).**

VolMon v2.5.0 introduces a high-throughput Rust + Tauri v2 storage engine across macOS and iOS (~4.9 MB native binary) with exact POSIX physical-block (`st_blocks * 512`) footprint accounting, inode (`st_dev, st_ino`) hardlink & APFS clone deduplication, default-off CloudStorage hydration protection (iCloud, Dropbox, OneDrive, Google Drive), interactive Top 50 Non-Overlapping Folder Ring Gauge & Sunburst drill-down, unified per-page Volume Switcher with already-offloaded guards, non-blocking Git & worktree discovery, direct `.tar.gz` archive streaming, 3-column Storage Flow Map, and desktop HUD cards.

---

## Downloads

- **macOS Universal/Apple Silicon Disk Image (`.dmg`, macOS 14+)**: [https://github.com/LowEffortDigital/VolMon/releases/latest/download/VolMon.dmg](https://github.com/LowEffortDigital/VolMon/releases/latest/download/VolMon.dmg)
- **All Releases**: [https://github.com/LowEffortDigital/VolMon/releases](https://github.com/LowEffortDigital/VolMon/releases)
- **Product Overview & Documentation**: [https://loweffort.digital/volmon.html](https://loweffort.digital/volmon.html)

---

## What's New in v2.5 (`v2.5.0`, Build 50)

- **Unified Rust + Tauri v2 Architecture**: Re-engineered with a shared native Rust core (`rustc 1.100`, `tauri v2`, Mach/BSD/POSIX C FFI) targeting both **macOS 14+** and **iOS / iPadOS 16+** from a single high-performance codebase.
- **Ultra-Lightweight Footprint**: Native release binary reduced to ~5–9 MB with sub-millisecond IPC, minimal RSS footprint, and near-zero idle CPU overhead.
- **Desktop HUD & Multi-Monitor Parity**: Borderless Liquid Glass desktop HUD windows with `kCGDesktopIconWindowLevel + 2` wallpaper pinning or `NSFloatingWindowLevel` always-on-top mode, magnetic `16pt` desktop grid snapping (`18pt` screen margin), click-through support, and Dock-free accessory mode (`NSApplicationActivationPolicyAccessory`).
- **Low Effort Suite Style Sync**: Instant cross-app synchronization (`~/Library/Application Support/LowEffortSuite/theme_sync.json`) of 9 Studio Color Themes, custom accent swatches, suite monograms (`PM`, `EM`, `VM`, `WM`), and HUD opacity across **PerfMon**, **EventMon**, **VolMon**, and **WebMon**.

---

## Highlighted Capabilities

- **Rust + Tauri v2 Storage Engine**
- **~4.9 MB Native Binary Footprint**
- **Top 50 Folder Ring Gauge & Sunburst**
- **Exact POSIX st_blocks Footprints**
- **APFS & Purgeable Space Telemetry**
- **Unified Per-Page Volume Switcher**
- **Already-Offloaded Folder Guard**
- **Inode & Symlink Deduplication**
- **Cloud Storage Hydration Guard**
- **Git & Linked Worktrees Manager**
- **Direct Compressed .tar.gz Streaming**
- **External Symlink Offload Planner**
- **3-Column Storage Flow Map**
- **12 Storage HUD Card Styles**
- **Low Effort Suite Theme Sync**
- **Zero External Telemetry**

---

## Privacy & License

- **100% On-Device Execution**: Zero cloud accounts required, zero third-party analytics SDKs, and zero PII harvesting. See [PRIVACY.md](PRIVACY.md) and [FEATURE_GUIDE.md](FEATURE_GUIDE.md).
- Licensed under the [MIT License](LICENSE) — Copyright © 2026 Low Effort Design Studios / Low Effort Digital.
