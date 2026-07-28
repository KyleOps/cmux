# Ghostty five-tab baseline memory

Symptom: Five idle Ghostty tabs reportedly retain at least 400 MB, while Otty and Termy retain about 110 MB.
User impact: Ghostty-based terminals consume roughly four times the baseline memory of native competitors before running meaningful workloads.
Source: User report and local reproduction.
Target surface: macOS.
Build/version: Ghostty 1.3.1 (15212) for the initial baseline; cmux a9a46c9bb1 with Ghostty af4dfb43ff for the fix.
Repro workload: Cold-launch one isolated 80×24 window, open five tabs total, leave each tab at an idle login shell, wait 30 seconds, then take five samples at five-second intervals.
Expected bad behavior: Peak app physical footprint near 400 MB and retained footprint materially above a renderer-reclaiming competitor.

## Results

All values are app-only physical footprint in decimal MB. Shell processes are recorded separately in each `*-processes.txt` file.

| App and policy | Retained | Peak | GPU categories |
| --- | ---: | ---: | ---: |
| Ghostty 1.3.1, five native tabs | 172.5 MB | 395.4 MB | 106.0 MB |
| Ghostty 1.3.1, one tab after closing four | 89.3 MB | 395.9 MB | 23.4 MB |
| Otty 1.3.0, default warm tabs | 250.6 MB | 396.5 MB | 191.6 MB |
| Otty 1.3.0, `freeze-inactive-tab = true` | 97.0 MB | 395.7 MB | 39.0 MB |
| Termy 0.2.30 | 96.2 MB | 286.2 MB | 30.1 MB |

Ghostty reproduces the reported roughly 400 MB number as peak footprint. Its steady five-tab footprint is 172.5 MB in this controlled workload. Closing four tabs releases 83.1 MB. GPU categories account for 82.6 MB, or 99.3%, of that reduction.

Otty supplies a direct control experiment. Its default warm-tab policy retains more than Ghostty, while its inactive-tab renderer reclamation drops the same five-tab workload to 97.0 MB. Termy independently settles at 96.2 MB.

Workload:
1. Confirm the target app is not already running.
2. Launch one isolated app instance with an 80×24 terminal grid and an empty shell history workload.
3. Open four additional tabs through the normal New Tab action.
4. Wait 30 seconds after the fifth prompt becomes idle.
5. Capture app-only physical footprint, resident size, compressed memory, dirty memory, and whole process-tree memory five times.
6. Capture `vmmap -summary` and `footprint` category attribution.

Stop condition: Five idle tabs are visible, the sample series is stable, and the largest retained categories have mapped-region attribution.

Owner: Ghostty Metal renderer surface lifecycle.
Invariant: Each additional idle surface should allocate only the terminal state and renderer resources required for its visible dimensions; shared font, glyph, and graphics resources remain process-wide.
Why the old path failed: Occlusion stops a hidden surface's display link but keeps its triple-buffered swap chain, IOSurfaces, and per-frame GPU objects alive.
Fix shape: Unrealize hidden tab renderers while preserving PTYs and terminal state, then realize the renderer before the tab becomes visible.
Proof that closes it: The same five-tab workload approaches the 96–97 MB competitor baseline, tab activation still renders immediately, and lifecycle tests cover repeated hide/show transitions.
