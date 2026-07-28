# Ghostty renderer cache memory investigation

- Date: 2026-07-28
- Owner: cmux renderer realization policy
- Workload: one window, one pane, six Ghostty terminal tabs, 20,000 fixed-width output lines per tab, every tab visited once, focus returned to the first tab
- Invariant: visible terminal and most recently used hidden terminal stay warm; older hidden renderers release after the existing 30-second idle window

## Rejected scrollback cap

An 8 MiB per-surface cap retained 8,598 of 20,000 lines versus all 20,000 on baseline. Median physical memory was 405 MB capped versus 407 MB baseline, and IOSurface was 23 MB for both. Ghostty idle scrollback compression already reclaims cold history, so the cap discarded 57% of history for about 2 MB.

## Candidate

Build `ghrend`, commit `99f0dc3bd3`, Blacksmith run `30396364794`.

- Immediately after visiting all six tabs: 647 MB physical, 698 MB peak, 136 MB IOSurface
- After the normal idle reclaim pass: 459 MB median physical, 698 MB peak, 45 MB IOSurface
- Re-entry into an evicted 20,000-line tab: 98 ms focus RPC, full output retained through line 20,000

The source default changes `maxWarmRenderers` from 12 to 2. The count includes the visible renderer, so one hidden renderer remains warm for immediate backtracking.

## Exact-parent baseline

Build `ghrbas`, commit `672b132a00`, fleet run `ghrbas-847cc0db52b6`. This commit differs from the candidate runtime by the renderer-cache default.

A macOS memory-pressure event contaminated the first pass by reclaiming hidden renderers. The controlled pass temporarily disabled renderer reclamation, realized all six renderers, sampled the default-12 steady state, then enabled reclamation with a temporary `maxWarmRenderers = 2` override and sampled the same process after idle. Both temporary defaults were deleted after capture.

| Same process | Physical | RSS | IOSurface |
| --- | ---: | ---: | ---: |
| Six warm renderers, default-12 outcome | 679 MB median | 487.1 MiB median | 136 MB |
| Two warm renderers, candidate policy | 500 MB median | 362.5 MiB median | 45 MB |
| Reduction | 179 MB (26%) | 124.6 MiB (26%) | 91 MB (67%) |

The separately built candidate reached 459 MB median physical and 45 MB IOSurface after idle. RSS is not compared across those two artifacts because Blacksmith built the candidate with Xcode 17F on macOS 26 while the fleet built the exact parent with Xcode 17C on macOS 15; the same-process capture removes that toolchain and shared-page residency difference.
