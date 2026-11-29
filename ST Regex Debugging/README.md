# ST Regex Debugging

SillyTavern test packs from the regex performance work (Nov 2026). Optional, not part of a release. Pick one tier, remove that tier's old scripts in the Regex extension, then import the test pack. An earlier split (TEST1 Perf / TEST2 Anim Gates) was folded into these two files; the originals remain reachable from history (`git show 6517652:beta/<name>`).

Built from the current **released** ST packs (Full sha256 `7e650ebd…`, Lite `ba1d2a22…`), not the RC06 ST files in `beta/`.

## What changed

- `06.36 Easel: Strip Dialogue-Color Tags` (the Dialogue Colors compatibility rule credited in the RC06 beta notes) now runs right after the cards open, before the voice rules turn every quote into a `<font><span>` pair, so it stops rescanning each rendered pair backward through the message. The rule stays enabled with its pattern untouched — only its position in the list moved.
- The standard old-message animation gate (`.mes:not(.last_mes)`) is added to the Heart Engine cards and the Board card shell, matching the gate the Monitor, scene headers and Marginalia cards already carry. The newest message keeps every animation.
- Rendered chat is unchanged: output is byte-identical across the full fixture suite (45/45 documents, both tiers). Long, dialogue-heavy replies render and stream faster — roughly 3-7x on HUD messages and up to ~1000x on long prose on Safari/JavaScriptCore.

## Files

| file | bytes | sha256 |
|---|---|---|
| `RC06 TEST Perf+Gates - Sola V5 Full - Regex Pack - ST.json` | 1,134,693 | `4f59ac4fb1508009e1f112da0613724098ca2dc08270c879bb800cf390a89188` |
| `RC06 TEST Perf+Gates - Sola V5 Lite - Regex Pack - ST.json` | 999,897 | `90884348b3965e8e23d8681c8eb3f580d4feaf235c8873296e59f8d6a4222379` |
