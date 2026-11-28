# Sola V5 Flame: RC06 beta

Release candidate 06 of Sola V5 Flame. Every build here comes from the same Lumi preset.

This folder holds the presets and the regex packs. The Complete files are not here.

## What's new since RC05

- **Model Patches 🩹** (`pick_patch`, section 16), off by default. Six short habit blocks, one per model family: Gemini, GLM, Kimi/Qwen, MiMo, DeepSeek, and a flash-tier block for small models. **Auto** reads the model name and picks a branch; nothing renders when no branch matches. In ST and Tavo they are six disabled prompts named `Model Patch: <family>`.
- **HTML Font Tags** joins the dialogue color pick, so the named palette can be written as plain `<font color="#hex">` tags for clients that strip CSS. Four modes: named colors, gradient, font tags, none.
- **The reasoning stack was reworked.** Story Review, Lightning Story Review and Stop Thinking So Hard tag every line `[canon]`, `[craft]` or `[spark]`, ask one creative question per section, and check a fact before the anchors lock. Each Mind gains a spoken `BEAT:` example. Post-History gains a `carry`: two things from the sheet that must show in the reply.
- **List of 20 📋** joins the names pick (`pick_names`): off, standard, randomized, or a 20-name draw in the thinking step for a name that will recur.
- **Optional JB 🔓 was rewritten** as an adult-manuscript frame with a three-way pick: off, voice, voice and permission.
- **Every block's comment was rewritten** and eight blocks were regrouped by what they do. None of it changes what the model receives.
- **Two display fixes.** `06.36 Easel: Strip Dialogue-Color Tags` stops dialogue color `<font>` wrappers from landing inside Sola's own Easel markup; `10.00 Header: Strip Dialogue Colors Font Tags` does the same inside scene headers.
- **Tavo packs cap the Easel audit scan.** `06.32` and `06.32a` look back from a `Check:` line to its opening card; in the Tavo packs that scan stops at 20,000 characters, which takes a long reply from roughly 60 ms to 25 ms on desktop. Lumi and ST keep the uncapped scan. A Check line more than 20,000 characters past its opening tag stays plain text in Tavo.
- **US spelling** throughout prompt text, comments, rule names and folder names.

## Which file do I want

**Easiest: a Complete file.** The preset and the Full or Lite regex pack in one file.

| | Lumiverse | SillyTavern |
|---|---|---|
| Complete (Full) | `☀️ 🧡 RC06 Sola V5 Flame Lumi - Complete 🧡 ☀️.json` | `☀️ 🧡 RC06 Sola V5 Flame ST - Complete 🧡 ☀️.json` |
| Complete Lite | `☀️ 🧡 RC06 Sola V5 Flame Lumi - Complete Lite 🧡 ☀️.json` | `☀️ 🧡 RC06 Sola V5 Flame ST - Complete Lite 🧡 ☀️.json` |

SillyTavern asks once whether to allow the embedded regex; say yes. There is no Tavo Complete (it doesn't work on Tavo): use the Tavo preset and one Tavo regex pack below.

**Or the pieces:** the base preset plus one regex pack. Full and Lite differ in how much display work the regex does; import one, never both.

| | Lumiverse | SillyTavern | Tavo |
|---|---|---|---|
| Preset | `☀️ 🧡 RC06 Sola V5 Flame Lumi 🧡 ☀️.json` | `☀️ 🧡 RC06 Sola V5 Flame ST 🧡 ☀️.json` | `☀️ 🧡 RC06 Sola V5 Flame Tavo 🧡 ☀️.json` |
| Full pack | `RC06 Sola V5 Full - Regex Pack - Lumi (Manual Folders).json` | `RC06 Sola V5 Full - Regex Pack - ST.json` | `RC06 Sola V5 Full - Regex Pack - Tavo.zip` |
| Lite pack | `RC06 Sola V5 Lite - Regex Pack - Lumi (Manual Folders).json` | `RC06 Sola V5 Lite - Regex Pack - ST.json` | `RC06 Sola V5 Lite - Regex Pack - Tavo.zip` |

The SillyTavern and Tavo packs leave out the `16.00 Crossroads` choice card and the `17.00 Council` notes drawer, because those prompt blocks are cut in those builds.

The full list of changes is in `Sola V5 - Changelog RC05 to RC06.md`.

## Thanks

Thanks to **Biotechie** for the Dialogue Colors compatibility patch: `06.36 Easel: Strip Dialogue-Color Tags` and `10.00 Header: Strip Dialogue Colors Font Tags (Scoped)`, which keep Dialogue Colors' `<font>` tags from breaking Sola's Easel and header markup. `10.00` ships as he wrote it; `06.36` ships as a forward-matching rewrite of the same idea.

## Files

| file | bytes | sha256 |
|---|---|---|
| `☀️ 🧡 RC06 Sola V5 Flame Lumi 🧡 ☀️.json` | 433,671 | `5bbb5f73cfeca81ab37070ca47d1424129d80ed5f5f203679741e94486a96406` |
| `☀️ 🧡 RC06 Sola V5 Flame ST 🧡 ☀️.json` | 373,773 | `cf5901dcf989d36c3c464506c328ea8a8def80a8b815f9777d23956bd6560ca0` |
| `☀️ 🧡 RC06 Sola V5 Flame Tavo 🧡 ☀️.json` | 375,737 | `a67e4e20ffbd770c9745e3da4b3205e55e67b2129971fb356db5e88e6af643ae` |
| `☀️ 🧡 RC06 Sola V5 Flame Lumi - Complete 🧡 ☀️.json` | 1,617,031 | `fe78ef81b87cb0d6aea70eb5c0fb9f4603bf9fe1013c6edc35eaaa6827a25bb6` |
| `☀️ 🧡 RC06 Sola V5 Flame Lumi - Complete Lite 🧡 ☀️.json` | 1,481,406 | `1efd83d43b03d5bc7428c65a3dee5f50846b7eea484340055b3a8fd53c0ed4d0` |
| `☀️ 🧡 RC06 Sola V5 Flame ST - Complete 🧡 ☀️.json` | 1,612,164 | `05010e75c40df484b08f33391424572aa0611fcd0b20cdb53566db1ba916f537` |
| `☀️ 🧡 RC06 Sola V5 Flame ST - Complete Lite 🧡 ☀️.json` | 1,476,703 | `af0206286ac23917b0bc7c6ebe5b7b495855e1632cedbfa63fc52d0d2c1e59b7` |
| `RC06 Sola V5 Full - Regex Pack - Lumi (Manual Folders).json` | 1,302,216 | `e8e3452231390b5e2e469ef511ebf2287588bf70a2fed98a309b0b8af910edad` |
| `RC06 Sola V5 Full - Regex Pack - ST.json` | 1,133,392 | `6ae090180abcc3fd5beb22e0a6c77e887a5361a8a06302eebed6e87d6b78b335` |
| `RC06 Sola V5 Full - Regex Pack - Tavo.zip` | 469,093 | `0495447063543d97dda6aa2f573fb6c873b2250f041ad75bb8a8dd4456937f5d` |
| `RC06 Sola V5 Lite - Regex Pack - Lumi (Manual Folders).json` | 1,165,893 | `c395d875b2166f5174db05961aac963b0a1215a767e780072fe90b1bbd3528b2` |
| `RC06 Sola V5 Lite - Regex Pack - ST.json` | 998,596 | `e55f2aeac2654d8396d2171d7c3f13dbdce982c50bfe24bd6d3aaf795a141aa2` |
| `RC06 Sola V5 Lite - Regex Pack - Tavo.zip` | 443,192 | `d44640393cce4e0ebca80fd2b2847e072473a0895836e95247b36c8e9414efe5` |

## Performance test builds (Nov 2026)

Optional SillyTavern test packs built from the current **released** ST packs (Full sha256 `7e650ebd…`, Lite `ba1d2a22…`), not the older RC06 ST files above. Pick one tier, remove that tier's old scripts, then import one test pack.

- **TEST1 Perf** — one display rule moved: `06.36 Easel: Strip Dialogue-Color Tags` (the Dialogue Colors compatibility rule credited below) now runs right after the cards open, before the voice rules turn every quote into a `<font><span>` pair; it no longer rescans each rendered pair backward through the message. The rule stays enabled and its pattern is untouched — only its position in the list changed. Output is byte-identical across the full fixture suite (45/45 documents, both tiers). Long, dialogue-heavy replies render and stream faster — roughly 3-7x on HUD messages and up to ~1000x on long prose on Safari/JavaScriptCore.
- **TEST2 Anim Gates** — adds the standard old-message animation gate (`.mes:not(.last_mes)`) to the Heart Engine cards and the Board card shell, the same gate the Monitor, scene headers and Marginalia cards already carry. The newest message keeps every animation; older Heart/Board cards stop replaying theirs.

| file | bytes | sha256 |
|---|---|---|
| `RC06 TEST1 Perf - Sola V5 Full - Regex Pack - ST.json` | 1,134,024 | `fa08c43525c7470c4b66f3f110bf3cbe4ea53da260b7efd677c0734825eb5a3a` |
| `RC06 TEST1 Perf - Sola V5 Lite - Regex Pack - ST.json` | 999,228 | `98a56fb4df509e9943db3430e67f8e7313c455e7c15ce67f1470bd4bf886e2de` |
| `RC06 TEST2 Anim Gates - Sola V5 Full - Regex Pack - ST.json` | 1,134,693 | `6630f8e3dd4b8f32f06416193eab3ca6beb9f0cdb9902c8f2cc6a87caa47ede7` |
| `RC06 TEST2 Anim Gates - Sola V5 Lite - Regex Pack - ST.json` | 999,897 | `4f09518b20141d90540e6f807fc29ffbd6f853646d20369e2248b000c7084ba6` |
