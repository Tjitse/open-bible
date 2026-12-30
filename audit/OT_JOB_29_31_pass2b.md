# Pass 2B Literary & Clean-Room Audit Report — Job (`JOB`) 29–31

- **Scope:** `JOB 29–31` (`3` chapters, `96` verses, `706` WLC tokens; `1` prose verse [`29:1`], `95` poetic verses)
- **Files Audited & Edited:** `translations/ot/JOB/ch_29.json`, `ch_30.json`, `ch_31.json`
- **Governing Standards:** `CHARTER.md` v2.0, `data/ot/glossary_wisdom.json`, `data/ot/JOB/brief_JOB.md`
- **Pass 3 Status:** `auditor_model: ""` preserved across all three chapters (`ch_29..31.json`)

---

## 1. Automated Verification Summary

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("JOB", 29)` | `([], [])` |
| `export_bible.audit_ot_chapter("JOB", 30)` | `([], [])` |
| `export_bible.audit_ot_chapter("JOB", 31)` | `([], [])` |
| `verify_wisdom.verify_range("JOB", range(29, 32))` | `0` non-auditor issues, `0` warnings (`auditor_model == ""` on `ch 29–31`, expected) |
| Divine Names | `H3068=0`, `H3069=0`, `H3050=0`, `0` all-caps `LORD` |
| Prose / Poetry & Line Parity | `29:1` prose (`0` `\n`); `95` poetic vv (`100%` `\n` parity across `OAV`/`OLV`/`ODV`); `31:40` = `3` lines (bicolon + colophon) |
| Ketiv / Qere (`4` vv / `5` pairs) | `4/4` (`30:11`, `30:22`, `31:11 [2×]`, `31:20`) — all follow Masoretic *Qere* with *Ketiv* documented |
| Word Ratios (`[0.85, 4.20]`) | `min = 1.20` (`29:1` `ODV`), `max = 3.80` (`31:8` `ODV`) |
| Typography & Hygiene | `0` ASCII quotes, `100%` balanced curly quotes (`ch 29` `1/1`, `ch 30` `0/0`, `ch 31` `2/2`; `29:18–20` spanning quote verified), `0` `behold`, `0` `shall`/`[...]`/contractions in `OLV`/`ODV`, `0` archaicisms, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language |

---

## 2. Preserved Pass 2A Fixes & Hard Locks

- **`29:14` `OLV`:** Untouched — preserves `a turban.`
- **`31:9` `OLV`:** Untouched — preserves `enticed by a woman,`
- **Pass 2A `OAV` bracket & note fixes (`30:3, 30:4, 30:13, 30:24, 30:25, 31:4, 31:20`):** `100%` preserved untouched
- **`30:29` `H8577a` (`תַּן`):** `jackals` locked across all `3` tiers
- **`31:12` `H11` (`אֲבַדּוֹן`):** `Abaddon` locked across all `3` tiers
- **Glossary Locks Honored:** `light` (`H216`), `darkness` (`H2822`), `the Almighty` / `Almighty [Shaddai]` (`H7706`), `God` / `God [Eloah]` (`H433`), `God` / `God [El]` (`H410`), `integrity` (`H8538`), `counsel` (`H6098`), `afflicted` (`H6041`)

---

## 3. Clean-Room & Poetic Craft Edits (`87` Verses / `89` Tier Fields)

### Chapter 29 (`23` `OLV` edits; `29:14` & `29:15` preserved)
- **`29:1` (`OLV`):** Aligned verbatim with `27:1` refrain (`Then Job raised his discourse once more and said:`), removing ESV `took up his discourse` echo.
- **`29:2–6` (`OLV`):** De-echoed KJV/ESV/NIV/BSB phrasing in iconic lament (`Oh, to be as in the months gone by, / the days when God kept watch over me,`; `when his lamp burned bright above my head, / and in his light I walked through the darkness,`; `when the secret counsel of God graced my tent,`; `while the Almighty still stayed beside me, / and my children gathered round me,`; `when my steps were bathed in rich curds, / and rock beside me spilled channels of oil.`).
- **`29:7–11` (`OLV`):** Replaced NIV/ESV gate and silence echoes with concrete, cadenced diction (`broad plaza`, `slipped back`, `clamped a palm over their mouths`, `voices of the nobles hushed away`).
- **`29:12–13, 29:16` (`OLV`):** De-echoed iconic charity claims (`freed the afflicted who cried aloud`, `blessing of the perishing fell upon me / set the widow’s heart singing with joy`, `probed the case of the stranger I had not met`). **`29:14`** (`a turban.`) and **`29:15`** (Hebrew chiasm `and feet to the lame was I.`) left intact.
- **`29:17–25` (`OLV`):** Removed added `peacefully` (`29:18`) and archaic `light of my countenance` (`29:24`), tightened rhythm and de-echoed ESV (`29:21–23, 29:25` preserving `comforts` link to `16:2`).

### Chapter 30 (`29` `OLV` edits + `1` `ODV` edit; `30:18` & `30:24` preserved)
- **`30:1` (`OLV`, `ODV`):** Sharpened scornful contrast (`jeer at me— / men whose fathers I would have scorned`); removed unattested `the sons of men` in `ODV`.
- **`30:2–15` (`OLV`):** De-echoed ESV/NIV throughout the wasteland and siege sections (`stark famine`, `broom roots serve them for bread`, `chased with shouts as though a thief`, `grim wadi ravines`, `a fool’s brood, a breed without a name`, `slip the bridle right before my face` preserving `רֶסֶן` metaphor, `trip my feet out from under me`, `speed my ruin; / no helper is needed to back them`, `my nobility is hunted off like the wind, / and my safety drifts past like a cloud`). Removed added `like wild donkeys` and `stinging` (`30:7`).
- **`30:16–23` (`OLV`):** De-echoed verbatim KJV/ESV echoes at `30:16` (`drains out within me; / days of affliction have me in their grip`), `30:20` (`cry aloud ... give no answer; / stand my ground, and you only gaze at me`), and `30:23` (`leading me back to death, / to the meeting-place fixed for all who live`). Preserved Qere `תּוּשִׁיָּה` (`substance`) at `30:22`.
- **`30:25–31` (`OLV`):** Removed KJV/ESV inverted phrasing at `30:25`, tightened `30:26–28, 30:30–31`, and kept `jackals` lock in fresh syntax at `30:29` (`To jackals I have become a brother, / and a companion to the ostriches.`).

### Chapter 31 (`34` `OLV` edits + `1` `OAV` de-archaization; `31:9, 31:10, 31:18, 31:20, 31:30` preserved)
- **`31:1–4` (`OLV`):** De-echoed verbatim ESV opening (`I sealed a covenant with my eyes; / how then could I stare at a virgin?`; `What share would I receive ... in the heights?`; `Does he not watch over my ways, / and tally every single step I take?`, trimming unattested `all` from `דְרָכָי`).
- **`31:5–8, 31:11–12` (`OLV` + `31:12` `OAV`):** Replaced archaic `unto` → `to` in `31:12` `OAV` while preserving `Abaddon`; refreshed `31:11` (`heinous crime` → `vile offense`) and `31:12` (`blaze devouring down to Abaddon`). **`31:9` (`enticed by a woman,`) untouched.**
- **`31:13–15` (`OLV`):** De-echoed ESV courtroom and shared-creation lines (`spurned the legal right`, `stands up to judge? / When he examines me`, `Did not my Maker craft him in the womb as well? / Did not a single Creator shape us in the womb?`).
- **`31:16–17, 31:19, 31:21–29, 31:31–34` (`OLV`):** Tightened wordy `31:31b` and replaced ESV echoes across wealth, astral-worship, enemy-love, hospitality, and Adam allusions (`refuge`/`fortress`, `gliding bright through the night`, `crime fit for the bench`, `masked my rebellion as Adam did, / burying my guilt within my own breast`).
- **`31:35–40` (`OLV`):** Elevated Job’s closing subpoena and land-oath (`If only there were someone to hear my case! / Here is my signature—now let the Almighty answer me! / Oh, for the scroll my accuser has written!`; `hoist it high ... wind it round my head`; `count of my steps; / like a prince I would draw near to him`; `plowed furrows have wept in chorus`; `snuffed out the breath of its owners`; `briers sprout ... rank weeds` + intact `3`-line colophon `The words of Job are ended.`).

---

## 4. Sign-Off

All Pass 2B literary, clean-room, typography, glossary, and Pass 2A preservation checks **PASS** with zero issues and zero warnings. `auditor_model` remains `""` in `ch_29.json`, `ch_30.json`, and `ch_31.json`, ready for Pass 3 final auditing.
