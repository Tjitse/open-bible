# Pass 2A Fidelity & Lexical Audit Report — 2 Samuel 20–21 (`2SA`)

- **Scope:** `translations/ot/2SA/ch_20.json` (26 vv, 443 WLC tokens) and `ch_21.json` (22 vv, 420 WLC tokens)
- **Base & Secondary Witnesses Checked:** WLC Hebrew/morph (`data/ot/2SA/ch_20..21.json`), Masoretic *Ketiv/Qere*, Swete LXX (`B`, `kaige` `βγ` recension), `glossary_historical.json`, `brief_2SA.md` DSS bounds
- **Status:** **PASS — 0 errors, 0 warnings** (`export_bible.audit_ot_chapter`: `20 ([], [])`, `21 ([], [])`); `auditor_model` left `""` for Pass 3 stamping.

---

## 1. Quantitative & Invariant Summary

| Check | `2SA 20` | `2SA 21` | Result |
|---|---:|---:|---|
| Verses / WLC Tokens | 26 / 443 | 22 / 420 | Match source |
| `H3068` (`YHWH` / `Yahweh`) | 1 (`20:19`) — OAV 1 / OLV 1 / ODV 1 | 7 (`21:1 [2×], 3, 6 [2×], 7, 9`) — OAV 7 / OLV 7 / ODV 7 | Exact per-verse match |
| `H3069` | 0 | 0 | Exact |
| `H430` (`אֱלֹהִים`) | 0 | 1 (`21:14` → `God`) | Exact |
| All-caps `LORD` (main tiers) | 0 | 0 | Clean |
| Masoretic *Ketiv/Qere* | **5/5** (`vv. 5, 8, 14, 23, 25`) | **10/10** (`vv. 4, 6, 9 [3×], 12 [2×], 16, 20, 21`) | 100% Qere in main tiers; Ketiv & Qere cited |
| `is_poetry` / `\n` | `0` `true` / `0` `\n` | `0` `true` / `0` `\n` | All strictly prose |
| Quotes / Brackets / Italics | 0 ASCII, balanced `“ ”`, 0 single `[...]` in OLV/ODV, 0 `*` | 0 ASCII, balanced `“ ”`, 0 single `[...]` in OLV/ODV, 0 `*` | Clean (multi-verse quotes properly paired across `20:18–19`, `20:20–21`, `21:5–6`) |
| Note hygiene leaks | 0 remaining | 0 remaining | Cleaned (`CHAPTER XX AUDIT`, `HTa`, `HVhp3ms`, `STRICT QUMRAN BOUNDS`, etc.) |
| DSS Bounds (`4Q51`, `1Q7`) | `1Q7` (`20:6–10`); `4Q51` (`20:1–2, 4, 9–14, 19, 21–25`); `0` `4Q52`/`4Q53` | `1Q7` (`21:16–19`); `4Q51` (`21:1, 3–6, 8–9, 12, 15–17`); `0` `4Q52`/`4Q53` | 100% within extant bounds |
| `auditor_model` | `""` | `""` | Preserved for Pass 3 |

---

## 2. Critical Cruces & Morphological Checks

1. **`2SA 21:19` (Elhanan / Goliath):** All three primary tiers faithfully translate **MT** (`Elhanan son of Jaare-oregim the Bethlehemite struck down Goliath the Gittite`), with **zero harmonization** to `1CH 20:5` (*Lahmi, brother of Goliath*) in main text. `exegetical_note` transparently explains `1CH 20:5`, the `אֹרְגִים` dittography, the consonantal parallel, and Swete `LXX-B` (`ἐν Ῥὸμ`, `Ἀριωργεὶμ`, `τὸν Γοδολίαν τὸν Χετταῖον`).
2. **`2SA 20:16–22` (Person/Gender/Number Audit):** Verified directly against WLC `morph`: **zero `2fs` tokens** occur in `20:16–22`; Joab is addressed as `2ms` (`קְרַב`, `אֵלֶיךָ`, `הַאַתָּה`, `שְׁמַע`, `אֲמָתֶךָ`, `אַתָּה`, `תְבַלַּע`), soldiers/citizens as `2mp` (`שִׁמְעוּ`, `אִמְרוּ`, `תְּנוּ`), and the wise woman speaks `1cs` (`וַאֲדַבְּרָה`, `אָנֹכִי`) with `3fs` narration (`וַתִּקְרָא`, `אֵלֶיהָ`, `וַתֹּאמֶר`, `וַתָּבוֹא`, `בְּחָכְמָתָהּ`). All English pronouns match MT.
3. **`2SA 21:1` (*bloodguilt*):** `אֶל־שָׁאוּל וְאֶל־בֵּית הַדָּמִים` tightened in OAV to `[the] house of bloodguilt [bloods]` (avoiding importing `LXX-B` `αὐτοῦ` into OAV).
4. **`2SA 21:10` (Rizpah) & `21:16` (`Ishbi-benob` K/Q):** Accurate rendering of Rizpah’s vigil (`חַיַּת הַשָּׂדֶה` = *wild beasts/animals*, overriding automated *kinsfolk* gloss) and `וישבו`/`וְיִשְׁבִּי` K/Q.
5. **Cross-References Verified:** `2SA 3:7`, `6:23`, `17:27`, `19:14` (MT = Eng `19:13`), `19:32` (MT = Eng `19:31`), `23:27`, `23:38`, `24:25` all confirmed against source JSON.
6. **`kaige` (`βγ`) Stratum:** Verified Swete `LXX-B` readings cited accurately throughout (`τῇ κερατίνῃ` at `20:1, 22`; `καί γε` at `20:26; 21:20`; `ἐν Γαβαὼν Σαοὺλ` fixed at `21:6`).

---

## 3. Itemized Surgical Edits Applied

### `translations/ot/2SA/ch_20.json` (9 verse edits / 11 fields)
| Verse | Field | Before → After | Rationale |
|---|---|---|---|
| `20:1` | `dynamic` | `back to your tents` → `back to his tents` | Aligns with MT `3ms` `לְאֹהָלָיו`, avoiding unintentional `LXX-B` `2ms` (`σου`) shift |
| `20:1` | `exegetical_note` | `CHAPTER 20 AUDIT & VERIFIED DSS BOUNDS:` / `STRICT QUMRAN BOUNDS:` / `LEXICAL LOCKS & OSHB OVERRIDES:` → dignified public scholarly prose | Removes internal audit-header jargon |
| `20:3` | `literary` | `to care for the house` → `to guard the house` | Matches `glossary_historical.json` `H8104` (`שָׁמַר`) OLV rendering (`keep / guard`) |
| `20:8` | `dynamic` | `a dagger-length sword` → `a sword` | Removes unattested modifier (`חֶרֶב` = bare *sword*) |
| `20:12` | `dynamic` | `was stopping to stare.` → `was stopping.` | Removes unattested flourish (`וְעָמָד` = *stood still*) |
| `20:13` | `exegetical_note` | Removed `(HVhp3ms)` | Removes raw OSHB morph tag |
| `20:14` | `dynamic` | `followed him inside.` → `followed him there as well.` | Preserves `אַף` (*also / as well*) |
| `20:14` | `exegetical_note` | Removed `, HTa` and cleaned `mis-tags` wording | Removes raw OSHB morph tag |
| `20:19` | `dynamic` | `the most peaceful and faithful people` → `the peaceful and faithful people` | Removes unattested superlative (`שְׁלֻמֵי אֱמוּנֵי`) |
| `20:21` | `dynamic` | `“Very well,” the woman replied to Joab, “his head…` → `The woman replied to Joab, “His head…` | Removes unattested conversational bridge |
| `20:22` | `dynamic` | `every man to his own tent.` → `every man back to his tents.` | Restores MT plural `לְאֹהָלָיו` and matches `20:1` inclusio |

### `translations/ot/2SA/ch_21.json` (3 verse edits / 5 fields)
| Verse | Field | Before → After | Rationale |
|---|---|---|---|
| `21:1` | `analytical` | `upon [his] house of bloodguilt [bloods]` → `upon [the] house of bloodguilt [bloods]` | Strictly reflects MT `בֵּית הַדָּמִים` without importing `LXX-B` `αὐτοῦ` into OAV |
| `21:1` | `dynamic` | `a severe famine struck the land… sought Yahweh’s presence in prayer.` → `a famine struck… sought Yahweh’s presence.` | Removes unattested `severe`, `the land`, and `in prayer` (does not over-specify mode of inquiry) |
| `21:1` | `exegetical_note` | `CHAPTER 21 AUDIT & VERIFIED DSS BOUNDS:` / `STRICT QUMRAN BOUNDS:` / `DIVINE NAME LOCK:` / `SYNTAX CRUX` → dignified public prose | Removes internal audit-header jargon |
| `21:5` | `dynamic` | `who tried to wipe us out` → `who wiped us out` | Preserves rhetorical force of Piel Qatal `כִּלָּנוּ` (*consumed / finished us off*) |
| `21:6` | `exegetical_note` | `ἐν Γαβαὼν ‘at Gibeon’` → `ἐν Γαβαὼν Σαοὺλ ‘at Gibeon of Saul’` | Exact Swete `LXX-B` quotation |

---

## 4. Verification Output

```text
20 ([], [])
21 ([], [])
Ch 20: OK | auditor_model='' | H3068=1 (OAV=1, OLV=1, ODV=1) | H3069=0 | H430=0 | LORD=0 | K/Q=5/5 | poetry=0 | nl=0 | asciiQ=0 | singleBrk=0 | mdItal=0 | leaks=0
Ch 21: OK | auditor_model='' | H3068=7 (OAV=7, OLV=7, ODV=7) | H3069=0 | H430=1 | LORD=0 | K/Q=10/10 | poetry=0 | nl=0 | asciiQ=0 | singleBrk=0 | mdItal=0 | leaks=0
```
