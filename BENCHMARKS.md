# Benchmarks

<p align="left">
  <a href="./README.md">Home</a>
  &nbsp;&middot;&nbsp;
  <a href="#cold-index-build">Cold Build</a>
  &nbsp;&middot;&nbsp;
  <a href="#query-latency">Queries</a>
  &nbsp;&middot;&nbsp;
  <a href="#worker-scaling">Scaling</a>
  &nbsp;&middot;&nbsp;
  <a href="#stress--edge-cases">Stress Tests</a>
  &nbsp;&middot;&nbsp;
  <a href="#known-outliers">Outliers</a>
  &nbsp;&middot;&nbsp;
  <a href="#reproduce-locally">Reproduce</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bench-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/bench-light.svg">
  <img alt="Vortex vs Everything 1.5a benchmark comparison" src="./assets/bench-dark.svg" width="100%">
</picture>

<br>

### Test Rig & Methodology

| Field | Value |
| :--- | :--- |
| **System** | Windows 11 · Intel Core i9-14900HX · NVMe SSD |
| **Dataset** | Live `C:\` NTFS volume (`1,568,617` records, `~391,600` directories) |
| **Cold Cache Purge** | Modified + Standby memory lists flushed before cold builds via elevated `NtSetSystemInformation` (`NTSTATUS = 0x0`) |
| **Baseline** | Everything `1.5.0.1409a` internal C engine (`-debug-log`, `32` threads) |
| **Vortex** | `6` worker threads · `NO_BUFFERING` MFT read · **zero exact-query result caching** |

---

## Cold Index Build

| Engine | Records | Build Time | Memory |
| :--- | ---: | ---: | :--- |
| **Vortex** (`6t`, live folder sizes + canonical sort) | `1,568,617` | **`912.70 ms`** | **`142.41–142.62 MB`** (`~95.3 B/rec`) |
| Everything `1.5a` (`index_folder_size=0`, `32t`) | `1,568,473` | `1,954.12 ms` wall (`1,728.13 ms` DB) | `151.10 MB` WS / `140.56 MB` Private |
| Everything `1.5a` (`index_folder_size=1`, `32t`) | `1,568,475` | `1,920.83 ms` wall (`1,782.39 ms` DB) | `156.99 MB` WS / `145.96 MB` Private |

<sub>Live Windows volumes average `~95.3 B/rec` due to longer system paths, directory topology, and live folder sizes. Uniform synthetic 15M-record runs average `54.4 B/rec`.</sub>

---

## Query Latency

Times below are **warm median** latencies against the live `C:\` index (`~1.57M` records). Every query executes directly against in-memory structures with no cached query-result maps.

| Query | Hits | Vortex (`6t`, warm med) | Everything `1.5a` (`32t` C engine) |
| :--- | ---: | :--- | :--- |
| `ntoskrnl.exe` | `4` | **`2.0 µs`** *(~`30 µs` cold first run)* | `5.435 ms` |
| `*.dll` | `88,258` | **`0.294 ms`** raw · **`0.603 ms`** Name · **`0.898 ms`** DM · **`0.986 ms`** Path | `4.343 ms` Name · `6.109 ms` Path · `7.895 ms` DM · `9.328 ms` Size |
| `e` | `1.03M` | **`1.379 ms`** raw · **`3.728 ms`** Name · **`5.181 ms`** DM · **`5.503 ms`** Size · **`6.733 ms`** Path | `11.057 ms` Name · `14.230 ms` Path · `14.841 ms` DM · `16.967 ms` Size |
| `in` | `374,255` | **`2.909 ms`** | `7.288 ms` Name · `9.099 ms` Path · `11.720 ms` Size · `27.429 ms` DM |
| `er` / `00` / `_x` | — | **`3.677 ms`** / **`2.367 ms`** / **`0.364 ms`** | `12.378 ms` / `13.636 ms` / `13.149 ms` |
| `windows\` / `users\` | — | **`1.594 ms`** / **`3.418 ms`** | `19.268 ms` / `17.041 ms` |
| `regex:^[^.]{20,40}\.[a-z]{2,4}$` | `123,168` | **`2.491 ms`** | `55.829 ms` *(`22.4×` slower)* |
| `regex:(a\|b\|c\|d\|e\|f\|g\|h).*\.dll$` | — | **`5.946 ms`** | `89.952 ms` *(`15.1×` slower)* |
| `regex:^[0-9a-f]{8}-[0-9a-f]{4}-` | — | **`1.209 ms`** | `59.742 ms` *(`49.4×` slower)* |
| `regex:.*(cache\|temp\|tmp\|bak\|old).*` | — | **`12.503 ms`** | `96.601 ms` *(`7.7×` slower)* |
| `*.log !temp !cache !debug` | — | **`0.357 ms`** | `9.816 ms` *(`27.5×` slower)* |
| `(system32\|syswow64\|winsxs) (config\|driver\|host)` | — | **`1.011 ms`** | `10.258 ms` *(`10.1×` slower)* |
| `!a !e !i` | — | **`7.155 ms`** | `13.311 ms` |
| `e !dll !mui !sys !exe !png !txt` | `849,306` | **`17.490 ms`** | `24.766 ms` |
| `parent:C:\Windows\System32` | `4,889` | **`6.7 µs`** | — |
| `empty: size:0` | — | **`460.3 µs`** | — |

<sub>`--bench` executes each live query once without warm-up, so the first exact lookup on a cold bucket reports DRAM latency (~`30 µs` for `ntoskrnl.exe`), dropping to `~2 µs` once cached in L1/L2 on repeat queries.</sub>

---

## Worker Scaling

Each row enforces the exact worker limit across every execution path.

| Query | Hits | `w=1` | `w=2` | `w=4` | `w=6` | Speedup (`1 → 6`) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `in` | `374,255` | `11.187 ms` | `5.975 ms` | `3.671 ms` | **`2.909 ms`** | **`3.85×`** |
| `e` | `1,025,878` | `2.243 ms` | `1.905 ms` | `1.445 ms` | **`1.379 ms`** | **`1.63×`** *(RAM-bw bound)* |
| `*.dll` | `88,258` | `0.405 ms` | `0.310 ms` | `0.324 ms` | **`0.294 ms`** | **`1.38×`** *(cache-resident)* |
| `^[^.]{20,40}\.[a-z]{2,4}$` | `123,168` | `9.979 ms` | `5.052 ms` | `3.172 ms` | **`2.692 ms`** | **`3.71×`** |
| `e !dll !mui !sys !exe !png !txt` | `849,306` | `77.082 ms` | `43.797 ms` | `27.101 ms` | **`17.490 ms`** | **`4.41×`** |

---

## Stress & Edge Cases

| Scenario | Result | Notes |
| :--- | :--- | :--- |
| **15M-record synthetic scale** | Build **`2,213 ms`** · RAM **`777.5 MB`** (`54.4 B/rec`) | `15.8 µs` needle · `586.7 µs` `250k`-hit `*.dat` · `6.78M` recs/s build |
| **ReDoS patterns** (`^(a\|a?)+c`, `.*.*.*.*.*z`, `^([a-z]+)*[0-9]$`) | **`2.219 ms`** / **`1.126 ms`** / **`5.998 ms`** | Linear-time execution, zero exponential blowup |
| **Malformed regex input** (`[unclosed`, `(abc`, `**`, `\`, `a{999999}`, `(a+)+$`) | **`0` panics · `0` hangs** | Rejected or evaluated safely in `0.000–7.604 ms` |
| **Instant impossible-query rejects** (`parent:` conflict, `Q:\`, `500`-char token) | **`< 1 µs`** | Down from `30–51 ms` |
| **200-level deep path** (`9,202` chars) | **`found = 1`** | No legacy `MAX_PATH` truncation |
| **Bulk delete (`100k` `.cpp` subtree)** | **`0.35 ms`** index update | `rem_cpp = 0`, exact byte-drop parity |
| **Parallel unlink (`20k` files, `2k` read-only)** | **`363.49 ms`** | `2.55×` faster than `std::fs::remove_dir_all` (`926.17 ms`) |
| **Recycle Bin (`IFileOperation`)** | **`57.77 ms`** | Full Windows Undo & long-path shell fidelity |
| **Contiguous `88k` `u64` size sum** (`704 KB`, L2) | **`7.6 µs`** (`~0.09 ns/file`) | Scattered live `1.03M` IDs measure `~3.02 ns/file` due to DRAM gather misses |
| **Concurrent storm** (`4` readers vs `2k` rapid mutations) | **`0.90 ms`** worst read | Lock-free reads, `rem_old = 0` |
| **Unicode & dev queries** (`café`, `école`, `straße`, `İstanbul`, `Cargo.toml`, `*.rs`, `*.cpp`, `*.py`, `.git`) | **`0.016–1.911 ms`** | Full diacritic & case-folding parity |
| **Deletion trap suite** | **`7 / 7` pass** | Subdir deletes, hardlinks, non-ASCII, FRN sequence reuse |

---

## Known Outliers

Numbers we haven't hidden:

| Scenario | Hits | Time | Context |
| :--- | ---: | ---: | :--- |
| First-ever `FullPath` sort (`*.dll`) | `88,258` | `109.475 ms` | One-time lazy Path Rank Table build; subsequent `1.03M`-hit sorts drop to `6.733 ms` |
| Full `NaturalName` sort (`e`) | `1,025,879` | `87.064 ms` | Frame-1 paints Top-K immediately so typing stays responsive |
| Missing relative multi-segment paths (`target\debug`, `..\..\windows\system32`) | `0` | `41.6` / `41.0 ms` | Full parent-chain scan on nonexistent relative chains |
| `*a` / `*?*?*` | `41k` / `1.50M` | `13.4` / `13.2 ms` | Unanchored wildcard scans |
| `size:1kb..2kb` / `empty:` | `143k` / `141k` | `9.2` / `9.3 ms` | Linear metadata sweeps |
| `regex:^[0-9a-z_.-]+$` | `1,531,300` | `10.863 ms` | Matches 97% of the volume |
| `*.d.ts` | `14,478` | `5.732 ms` | Compound extension misses the single-extension bucket (`*.rs` is `0.093 ms`) |

---

## Reproduce Locally

Run the built-in benchmark directly on your own machine:

```powershell
.\vortex.exe --bench | Out-Host
```

<sub>`--bench` runs isolated synthetic 250k parity checks, a temporary 10k-file walkthrough (cleaned automatically), and — when run from an elevated shell — live queries against your `C:\` volume.</sub>
