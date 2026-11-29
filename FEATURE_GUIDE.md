# VolMon Feature Guide (v2.5.0)

**VolMon** (`com.loweffort.volmon`) is Low Effort Digital's native macOS & iOS storage intelligence utility for inspecting APFS drive capacity, exploring recursive directory footprints, visualizing Top 50 Non-Overlapping Folder Ring Gauges, managing Git repositories & linked worktrees, offloading heavy folders via transparent POSIX symlinks, streaming `.tar.gz` / `.zip` backups, and safely moving reclaimable caches to Trash.

---

## 1. Overview Dashboard
- **Mounted Drives Grid**: Displays internal APFS volumes and external Thunderbolt/USB4 SSDs with segmented 5-category usage bars, Decimal GB (`1e9`) + Binary GiB (`1024^3`), Raw Free + APFS Purgeable Space telemetry, 1-click `Reclaim Purgeable Snapshots`, and `Browse Files →`.
- **3 Action Hero Cards**: Live totals and 1-click navigation for `Smart Cleanup`, `External Offload`, and `Backup & Archive`.
- **Overall Folders Consuming Drive Space**: Interactive drill-down explorer with 120px proportional size bars, GB + GiB readouts, `% of drive`, symlink/offload badges, and inline `Subfolders ›`, `Offload`, `Archive`, `Move to Trash`, and `Reveal in Finder` actions.

## 2. Folder Ring Gauge (Top 50 Non-Overlapping Sunburst)
- **Zero Double-Counting Residual Math**: Subtracts Top-50 descendant bytes from parent containers (`exclusive_bytes = total_bytes - children_in_top50_bytes`) so slices never exceed 100%.
- **3 Display Modes**: `Sunburst (Parent + Top 50)`, `Single Ring (Top 50 Exclusive)`, and `Parent Roots Only`, with slice zoom, searchable Top-50 ranked legend, and full table underneath.

## 3. Large Files & Folders Explorer
- **12 Customizable Columns**: `★`, `Status`, `Name`, `Category`, `Kind`, `Size`, `% Drive`, `Items`, `Volume`, `Last Accessed`, `Action Plan`, and `Full Path` — sortable, resizable, reorderable, and toggleable.
- **Storage Item Inspector**: Bottom inspector with General Space metrics, 1-click Offload/Archive/Trash/Finder actions, and XML/JSON manifest export.

## 4. Storage Flow Map & Directory Hierarchy Tree
- **3 View Modes**: `3-Column Bezier Storage Flow Map` (`Volumes → Categories → 4 Action Tiers` with click-to-isolate node lock), `Top 50 Folder Ring Gauge`, and expandable `Directory Hierarchy Tree`.

## 5. External Offload & Already-Offloaded Guard
- **3 Offload Strategies**: `Move & Symlink Back (Transparent)`, `Copy & Verify Only (Mirror)`, and `Move & Leave .volman-stub` + 1-click local restore and `OFFLOADED ✓` double-offload prevention.

## 6. Backup & Archive Builder
- **3 Layout Templates & 3 Archive Formats**: `.tar.gz`, `.zip` (`ditto`), and `Structured Folder + Manifest` (`rsync -aH`) with SHA-256 `archive_manifest.json`, optional post-verify SSD source auto-reclaim (via macOS Trash), and Completed Archives Catalog.

## 7. Smart Cleanup & Advanced Mode Audit Log
- **6 Cleanup Rule Groups**: Moves selected caches & installers safely to `~/.Trash` (`SystemPathGuard` protected), `.metadata_never_index` APFS clone overcount guard, and opt-in **Advanced Mode** with ISO-8601 activity logging (`~/.loweffort/volman/volman_advanced_activity.log`).

## 8. Git / GitHub & Linked Worktrees Manager
- Discovers local Git repositories, GitHub remote slugs, commit age, dirty/unpushed status, `.git` pack sizes, build artifacts (`target`, `node_modules`, `.build`), and linked/orphaned worktrees with 1-click `Prune`, `Trash & Prune`, `Clean Build Artifacts`, `git gc`, `Archive`, and `Offload`.

## 9. 5-Subtab Settings, Cloud Hydration Guards & Widget Gallery
- **`General`**, **`Menu Bar`**, **`Widgets`** (4 built-in HUDs + **Widget Gallery** 6 presets × 8 chart styles + **Custom Modular HUD Builder**), **`Display`** (9 Studio Themes, Suite Style Sync, `VM`/`VO`/`LE` monograms, per-category color pickers), and **`Behaviours`** (Amber/Red alert sliders).
