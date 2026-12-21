<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="Vortex — Native Windows NTFS File Explorer" src="./assets/hero-dark.svg" width="100%">
</picture>

<p align="center">
  <a href="https://github.com/Dhanesh-code/vortex/releases"><strong>Download Beta</strong></a>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="#performance">Benchmarks</a>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="#capabilities">Capabilities</a>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="#pricing">Pricing</a>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="./SECURITY.md">Security</a>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="./LICENSE">License</a>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="https://github.com/Dhanesh-code/vortex/discussions">Discussions</a>
</p>

<br>

A native Windows 10/11 file explorer engineered in Rust. Vortex reads NTFS metadata directly for sub-millisecond search across millions of files, displays exact folder sizes everywhere in the interface, and runs completely offline in ~142 MB of memory.

<br>

## Performance

Every run clears the Windows standby cache before cold indexing and executes queries directly against the live index without exact-query result caching.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bench-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/bench-light.svg">
  <img alt="Vortex vs Everything 1.5a benchmark comparison" src="./assets/bench-dark.svg" width="100%">
</picture>

<sub>Full methodology, worker scaling curves, ReDoS immunity tests, 15M-record scale runs, and known remaining outliers are published in <a href="./BENCHMARKS.md">BENCHMARKS.md</a>.</sub>

<br>

## Capabilities

| Area | Included in Vortex |
| :--- | :--- |
| **Navigation & Views** | Tabs, session restore, pinned folders, color tags, Recent Files · Interactive breadcrumb bar with subfolder dropdowns, drive switcher, and inline path editing (`Ctrl+L`) · Details List, Grid, Tiles, Gallery, Dual-Pane Commander (`F3`), Quad-Pane `2×2`, Miller Columns (`Ctrl+3`), Flat / Branch view (`F4`) · Grouping, natural numeric sorting, dark / light / Nord themes |
| **Search & Indexing** | Sub-millisecond full-volume NTFS search across 1.5M+ records with zero query caching · Wildcards, boolean logic (`\|`, `!`, grouping), linear-time regex, Unicode & diacritic folding · `ext:`, `size:`, `dm:`, `parent:`, `path:`, `empty:`, `depth:`, `is:folder` · Instant folder sizes inline in the list, Properties dialog, and This PC dashboard |
| **File Operations & Shell** | Parallel POSIX-semantics permanent delete, COM `IFileOperation` Recycle Bin, Undo (`Ctrl+Z`) · Live transfer progress with cancel, conflict prompts, and optional hash checks · Native Windows context menu, shell extensions, Share sheet, Send To, cross-app drag and drop · USB/MTP phone detection, WSL distro access, Save As / Open dialog bridge · Properties with NTFS ACLs, Alternate Data Streams (ADS), and Previous Versions (VSS) |
| **Built-In Power Tools** | QuickLook preview (`Space`) for images, PDFs, code/text, and media · Disk Space Treemap (`Alt+X`) · Duplicate Finder & Storage Hygiene (hash & perceptual image matching) · Batch Rename (`Ctrl+M`) and Rule-Based Selection (`Ctrl+Shift+S`) · Directory Compare & Sync (`F6`), Scrap Basket collections, Archive browser, Binary Split/Merge · Hex / Log Streamer for large files · Automation Macros (`Alt+M`), Command Palette (`Ctrl+K`), FTP / SFTP / WebDAV / ADB browser |
| **Privacy & Safety** | Zero accounts, telemetry, crash daemons, or outbound network connections · RTLO/bidi filename spoofing indicator · Mark-of-the-Web (`Zone.Identifier`) unblock control |

<br>

## Pricing

> **Public Beta (`v0.1.x`):** Every Free and Pro feature is unlocked for **6 months** from each beta build date. When a beta build expires, Vortex never locks you out of your files — update to the latest release or continue seamlessly in **Free Personal**.

| Tier | Price | What you get |
| :--- | :--- | :--- |
| **Free Personal** | **$0** forever | Core explorer, tabs, instant NTFS search, live folder sizes, breadcrumbs, QuickLook, native context menus & Share, drag & drop, Recycle Bin, light/dark/Nord themes, portable mode |
| **Personal Pro** | **$29** one-time | Everything in Free Personal, plus Dual & Quad-Pane Commander, Miller Columns, Disk Space Treemap, Duplicate Finder & Hygiene, Batch Rename, Directory Compare & Sync, Automation Macros, FTP/SFTP/WebDAV/ADB browser, Archive browser, Hex / Log Streamer, Scrap Basket, NTFS Streams & VSS, commercial use · *1 year of updates with perpetual fallback* |
| **Lifetime Pro** | **$59** one-time | Everything in Personal Pro, plus lifetime major and minor updates, priority feature voting, and a commercial license for up to 3 PCs |

No subscriptions. Offline licensing arrives with `v1.0` via **Dodo Payments** — receive a signed offline license key once, paste it into Vortex, and stay 100% offline forever.

<br>

## Quick Start & Verification

Download `vortex-v0.1.0-beta-win-x64.zip` and `SHA256SUMS.txt` from [Releases](https://github.com/Dhanesh-code/vortex/releases), extract, and launch `vortex.exe`. No installer or registry edits are required to evaluate it.

```powershell
# Confirm download integrity against SHA256SUMS.txt
Get-FileHash .\vortex.exe -Algorithm SHA256

# Run the built-in benchmark directly on your own C:\ volume
.\vortex.exe --bench | Out-Host

# Print scrubbed diagnostics (zero file or folder paths)
.\vortex.exe --diag | Out-Host
```

To independently verify privacy, watch `vortex.exe` in **Process Monitor**, **GlassWire**, or **Windows Firewall** — it opens zero outbound sockets.

> **SmartScreen notice:** `v0.1.x` beta builds are currently unsigned, so Windows SmartScreen displays an unrecognized-app warning on first run. Verify `SHA256SUMS.txt` and the linked VirusTotal scan on the release page before continuing. See [SECURITY.md](./SECURITY.md) for full details.

<br>

## Feedback

- **Bug reports:** **Settings &rarr; About &rarr; Report a Bug** inside Vortex, or open a [bug report](https://github.com/Dhanesh-code/vortex/issues/new?template=bug_report.yml).
- **Ideas & questions:** [GitHub Discussions](https://github.com/Dhanesh-code/vortex/discussions).

---

<sub>Windows 10 / 11 (x64) &middot; Proprietary &mdash; see <a href="./LICENSE">LICENSE</a> &middot; Created by Dhanesh Singh &middot; Public beta scheduled for December 22, 2026 at 19:15 IST.</sub>
