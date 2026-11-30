# ST Regex Debugging

SillyTavern test packs from the regex performance work (Nov 2026). Optional, not part of a release. Pick one tier, remove that tier's old scripts in the Regex extension, then import the test pack. Earlier splits (TEST1 Perf / TEST2 Anim Gates, then RC06 TEST Perf+Gates) were folded into these two files; the originals remain reachable from history (`git show b8df643:"ST Regex Debugging/RC06 TEST Perf+Gates - Sola V5 Full - Regex Pack - ST.json"`).

Built from the current **released** ST packs (Full sha256 `7e650ebd…`, Lite `ba1d2a22…`), not the RC06 ST files in `beta/`, and carrying both the RC06 perf pass and the WIP 03 regex pass.

## What changed

- `06.36 Easel: Strip Dialogue-Color Tags` (the Dialogue Colors compatibility rule credited in the RC06 beta notes) now runs right after the cards open, before the voice rules turn every quote into a `<font><span>` pair, so it stops rescanning each rendered pair backward through the message. The rule stays enabled with its pattern untouched — only its position in the list moved.
- The standard old-message animation gate (`.mes:not(.last_mes)`) is added to the Heart Engine cards and the Board card shell, matching the gate the Monitor, scene headers and Marginalia cards already carry. The newest message keeps every animation.
- **WIP 03 — protected tags:** `00.01 Prose: Unwrap Hard-Wrapped Lines` now also protects `sola_board`, so an unbulleted Board outside the HUD renders instead of losing rows. One tag added to the existing alternation; nothing else in the pattern changed.
- **WIP 03 — Monitor idle motion:** the nine `infinite` declarations in `04.01 Card: Sola's Monitor` are now finite. REC 4 cycles, both ECG sweeps 3 at their existing beat-relative speeds, glitch 2, snow 5 in both static placements, tremble 2, ache 2, static text 2. Timings, keyframes, selectors, drawer behaviour and existing reduced-motion rules are untouched. This caps Monitor's idle animation; it is not a pack-wide animation cap, and the other cards keep theirs.
- Rendered chat is unchanged: output is byte-identical across the full fixture suite (45/45 documents, both tiers). Long, dialogue-heavy replies render and stream faster — roughly 3-7x on HUD messages and up to ~1000x on long prose on Safari/JavaScriptCore.

## Files

| file | rules | bytes | sha256 |
|---|---:|---:|---|
| `WIP03 Perf Test - Sola V5 Full - Regex Pack - ST.json` | 491 | 1,134,641 | `40b4ae4c4505de8c728369fd442864eda18cccf33f19e7c6c089bf1f910fa86b` |
| `WIP03 Perf Test - Sola V5 Lite - Regex Pack - ST.json` | 488 | 999,845 | `41d21259bd15dec487a88184c235a8b5349136b8c0d0a3fca01d8957cc54d2df` |

No rules were added, removed or retargeted in either tier: same script names, same order, same count as the RC06 files they replace. Diff against those files shows exactly two changed fields per tier — the `00.01` pattern and the `04.01` stylesheet.
