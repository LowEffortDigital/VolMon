# VolMon v2.5.0 (`VM`) — Native APFS Storage Suite

**APFS Volume Analyzer, Top 50 Folder Sunburst, Smart Cleanup, External Offload, Archive & Git Worktree Suite — by [Low Effort Digital](https://loweffort.digital).**

VolMon v2.5.0 delivers high-throughput multi-threaded storage intelligence across macOS and iOS (~4.9 MB native binary) with exact POSIX physical-block (`st_blocks * 512`) footprint accounting, inode (`st_dev, st_ino`) hardlink & APFS clone deduplication, default-off CloudStorage hydration protection (iCloud, Dropbox, OneDrive, Google Drive), interactive Top 50 Non-Overlapping Folder Ring Gauge & Sunburst drill-down, unified per-page Volume Switcher with already-offloaded guards, non-blocking Git & worktree manager, direct `.tar.gz` / `.zip` archive streaming, Smart Cleanup with Advanced Mode audit logging, 3-column Storage Flow Map, and desktop HUD cards.

---

## Downloads

- **macOS Universal/Apple Silicon Disk Image (`.dmg`, macOS 14+)**: [https://github.com/LowEffortDigital/VolMon/releases/latest/download/VolMon.dmg](https://github.com/LowEffortDigital/VolMon/releases/latest/download/VolMon.dmg)
- **All Releases**: [https://github.com/LowEffortDigital/VolMon/releases](https://github.com/LowEffortDigital/VolMon/releases)
- **Product Overview & Documentation**: [https://loweffort.digital/volmon.html](https://loweffort.digital/volmon.html)

---

## What's New in v2.5 (`v2.5.0`, Build 57)

- **Parallel POSIX Physical-Block Engine**: Multi-threaded directory walker measuring real `st_blocks * 512` physical footprints, skipping `SF_DATALESS` cloud stubs without hydration, deduplicating hardlinks and APFS clones, and preserving symlink visibility with `OFFLOADED ✓` status badges.
- **Top 50 Non-Overlapping Folder Ring Gauge**: Zero double-counting residual slice math across Sunburst, Single Ring, and Parent Root views with interactive slice zoom and ranked search.
- **Smart Cleanup + Advanced Mode Audit Log**: 6 cleanup rule groups moving caches and installers safely to macOS Trash (`~/.Trash`), `SystemPathGuard` protection, `.metadata_never_index` APFS clone overcount prevention, and timestamped ISO-8601 Advanced Mode activity logging.
- **Git / GitHub & Linked Worktrees Manager**: Discovers local repositories, GitHub remotes, commit age, dirty/unpushed working trees, `.git` pack sizes, build artifacts (`target`, `node_modules`, `.build`), and linked/orphaned worktrees with 1-click Prune, Trash, Archive, Offload, and `git gc`.
- **Desktop HUD Gallery & Low Effort Suite Sync**: 4 built-in HUDs, Widget Gallery (6 presets × 8 chart styles), Custom Modular HUD Builder, Menu Bar Token Designer, and instant style synchronization across **PerfMon**, **EventMon**, **VolMon**, and **WebMon**.

---

## Privacy & License

- **100% On-Device Execution**: Zero cloud accounts required, zero third-party analytics SDKs, and zero PII harvesting. See [PRIVACY.md](PRIVACY.md) and [FEATURE_GUIDE.md](FEATURE_GUIDE.md).
- Licensed under the [MIT License](LICENSE) — Copyright © 2026 Low Effort Design Studios / Low Effort Digital.
