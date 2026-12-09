# LEDGER — escape (sibbamala.com/escape)

| date | card | what landed |
|---|---|---|
| 2026-12-09 | MC 13274 (anchor 13273) | Owner's single-file 3D escape game published VERBATIM as `index.html` (sha256 803cf2c5…c620db, 60351 B, byte-identical served == repo == owner attachment); `hosting.yaml` on the vm106 public-repo reconciler lane with 4 product probes (each refused a planted defect in the staging negative control); published through the lane: 12:18 UTC discovered → 12:34 staging gate GREEN (22 checks) → 12:49 `HOST @/escape` → 12:50:25 first live 200. POST-PUBLISH ACCEPTANCE `RESULT=PASS` (`.audits/20261209-1252-postpublish/`): pixels 0.151 stddev / 34733 colours, vision read the title + hero cards, `start → #game-hud` flow asserted on visibility, 8 subresources all 2xx/3xx, 0 console errors before AND after interaction, NO waivers. |

STATUS: LIVE — https://sibbamala.com/escape/

Next action: none owed. The owner feeds new game versions as a fresh HTML file; the update is
`cp <new file> index.html` + push (the reconciler publishes it within ~2 ticks, and the served
bytes are re-probed by `hosting.yaml`'s gates on every publish).
