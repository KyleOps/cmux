# Ghostty versus Alacritty retained-memory comparison

Symptom: Compare retained app-process memory after both terminal integrations release hidden renderers.
User impact: Decide whether Alacritty still offers a meaningful memory advantage after the Ghostty integration fix.
Source: User-requested local benchmark.
Target surface: macOS terminal runtime.
Build/version/tag: commit c06be8794f with defaultMaxWarmRenderers set to 2; tags acmp and gcmp.
Repro workload: One window and pane, six terminal tabs, 20,000 fixed-width lines per tab, every tab visited, focus returned to the first tab, normal idle renderer sweep completed.
Expected bad behavior: One backend retains materially more app-process memory under an identical terminal workload.

Both builds use the same source and submodule revisions. The only source difference is TerminalSurfaceRuntimeDependencies backend selection, Alacritty versus Ghostty.
