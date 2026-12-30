# OT Batch P10 — Leviticus 1–10 ODV (`dynamic`) Polish Audit Report

**Scope:** `json/ot/LEV/ch_01.json` – `ch_10.json` (252 verses, 85 verses edited; `dynamic` field ONLY)  
**Division Glossary:** `reader\data\PENTATEUCH_glossary.json`  
**Source Hebrew:** `data\ot\LEV\ch_01.json` – `ch_10.json`  
**Verifier:** `export_bible.audit_ot_chapter("LEV", ch, src, tr)`

---

## Section 1: Before / After Non-`dynamic` SHA-256

Computed across all non-`dynamic` JSON fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) for `ch_01.json`–`ch_10.json`:

| Snapshot | SHA-256 |
| --- | --- |
| **Before** | `ee16f85409108f0dc80dcf9c4541fbd5b9e19e4acee31d9faa797d96db64b0a7` |
| **After** | `ee16f85409108f0dc80dcf9c4541fbd5b9e19e4acee31d9faa797d96db64b0a7` |
| **Match** | **IDENTICAL (`True`)** |

---

## Section 2: Per-Chapter Quantitative Metrics Table

| Ch | Verses | OLV Words | ODV Before | ODV After | Δ (After−Before) | Δ (After−OLV) | `;` | `—` | `>=32w` | Ratio Min–Max | Errs | Warns |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: |
| 1 | 17 | 499 | 476 | 470 | -6 | -29 | 0 | 0 | 0 | 1.22–3.00 | 0 | 0 |
| 2 | 16 | 453 | 415 | 404 | -11 | -49 | 0 | 0 | 0 | 1.50–3.14 | 0 | 0 |
| 3 | 17 | 473 | 426 | 420 | -6 | -53 | 0 | 0 | 0 | 1.29–2.50 | 0 | 0 |
| 4 | 35 | 1,095 | 1,028 | 989 | -39 | -106 | 0 | 0 | 0 | 1.00–2.60 | 0 | 0 |
| 5 | 26 | 854 | 830 | 756 | -74 | -98 | 0 | 0 | 0 | 1.16–2.85 | 0 | 0 |
| 6 | 23 | 628 | 624 | 571 | -53 | -57 | 0 | 0 | 0 | 1.20–2.60 | 0 | 0 |
| 7 | 38 | 974 | 910 | 859 | -51 | -115 | 0 | 0 | 0 | 1.00–2.71 | 0 | 0 |
| 8 | 36 | 1,004 | 941 | 865 | -76 | -139 | 0 | 0 | 0 | 0.97–2.40 | 0 | 0 |
| 9 | 24 | 637 | 598 | 583 | -15 | -54 | 0 | 0 | 0 | 1.40–2.80 | 0 | 0 |
| 10 | 20 | 630 | 610 | 536 | -74 | -94 | 0 | 0 | 0 | 1.00–2.33 | 0 | 0 |
| **Total** | **252** | **7,247** | **6,858** | **6,453** | **-405** | **-794 (-11.0%)** | **0** | **0** | **0** | **0.97–3.14** | **0** | **0** |

**Baseline → After Delta Highlights:**
- `;`: `23` → **`0`**
- `—`: `29` → **`0`**
- Sentences `>=32w`: `45` → **`0`**
- `sin offering` (inconsistent term confined to ch. 5): `6` → **`0`** (harmonized to **`purification offering`** across all 10 chapters, matching chs. 4, 6–10 and `PENTATEUCH_glossary.json`)
- Contractions: `2` dignified conversational human-dialogue contractions (`LEV 10:17` `didn’t`, `LEV 10:18` `wasn’t`). All legal/ritual prose, divine speeches, and covenant formulas remain uncontracted.

---

## Section 3: Notable Before / After Samples

- **LEV 1:5** (split 37w sentence)
  - *Before:* Then he must slaughter the young bull before Yahweh, and Aaron’s sons, the priests, are to present the blood and splash it against all sides of the altar standing at the entrance of the tent of meeting.
  - *After:* Then he must slaughter the young bull before Yahweh. Aaron’s sons, the priests, will present the blood and splash it against all sides of the altar at the entrance of the tent of meeting.
- **LEV 2:13** (removed `;`, tightened repetition)
  - *Before:* Season every grain offering you bring with salt. Never leave out the salt of the covenant of your God from your grain offering; you must present salt with all your offerings.
  - *After:* Season every grain offering with salt. Never leave out the salt of the covenant of your God from your grain offering. Present salt with all your offerings.
- **LEV 3:9** (removed em-dashes, split 39w sentence)
  - *Before:* From the fellowship offering he is to present as a food offering to Yahweh its fat—the entire fat tail cut off close to the backbone—along with the fat covering the internal organs and all the fat connected to them,
  - *After:* From the fellowship offering he must present its fat as a food offering to Yahweh. This includes the whole fat tail, cut off close to the backbone, the fat covering the internal organs, and all fat attached to them,
- **LEV 4:11–12** (removed cross-verse em-dash, split 33w sentence, removed redundant `completely`)
  - *Before:* (11) But the bull’s hide and all its flesh, together with its head, its lower legs, its internal organs, and its dung— (12) that is, all the rest of the bull—he must carry outside the camp to a ceremonially clean place where the altar ashes are poured out, and burn it up on a wood fire. It must be burned completely where the ashes are poured out.
  - *After:* (11) But the bull’s hide and all its flesh, along with its head, lower legs, internal organs, and dung, (12) that is, all the rest of the bull, he must carry outside the camp to a ceremonially clean place where the ashes are poured out. There he will burn it on a wood fire, right where the ashes are poured out.
- **LEV 5:6** (harmonized `sin offering` → `purification offering`, removed em-dashes, split 35w sentence)
  - *Before:* Then he must bring the penalty for his sin to Yahweh—a female lamb or a female goat from the flock as a sin offering—and the priest will make atonement on his behalf for his sin.
  - *After:* Then he must bring his penalty to Yahweh: a female lamb or female goat from the flock as a purification offering. The priest will make atonement for his sin.
- **LEV 6:18** (removed `;`, split 39w sentence)
  - *Before:* “Speak to Aaron and his sons and tell them, ‘These are the instructions for the purification offering: the purification offering must be slaughtered before Yahweh in the same place where the burnt offering is slaughtered; it is most holy.
  - *After:* “Speak to Aaron and his sons: ‘These are the instructions for the purification offering. It must be slaughtered before Yahweh where the burnt offering is slaughtered. It is most holy.
- **LEV 7:21** (removed em-dashes, split 33w sentence)
  - *Before:* Anyone who touches anything ceremonially unclean—whether human impurity, an unclean animal, or any unclean detestable creature—and then eats meat from the fellowship offering belonging to Yahweh must be cut off from his people.
  - *After:* Suppose anyone touches anything ceremonially unclean: human impurity, an unclean animal, or an unclean detestable creature. If he then eats meat from Yahweh’s fellowship offering, he must be cut off from his people.
- **LEV 8:24** (split 35w sentence, tightened anatomy)
  - *Before:* Then he brought Aaron’s sons forward and applied some of the blood to the lobes of their right ears, to the thumbs of their right hands, and to the big toes of their right feet. Afterward, Moses splashed the rest of the blood against all sides of the altar.
  - *After:* Then he brought Aaron’s sons forward. He put blood on their right earlobes, right thumbs, and right big toes. Afterward, Moses splashed the rest against all sides of the altar.
- **LEV 10:1** (removed stiff `Now ` opener, em-dash, 32w sentence)
  - *Before:* Now Aaron’s sons Nadab and Abihu each took his censer, put fire in it, placed incense on the fire, and presented unauthorized fire before Yahweh—something he had not commanded them to do.
  - *After:* Aaron’s sons Nadab and Abihu each took his censer, put fire in it, and laid incense on it. They presented unauthorized fire before Yahweh, which he had not commanded.
- **LEV 10:17–19** (natural conversational contractions in Moses's rebuke; dignified grief in Aaron's reply; `Yahweh` lock preserved)
  - *Before:* (17) “Why did you not eat the purification offering in the sanctuary area? It is most holy, and it was given to you to bear the guilt of the community and make atonement for them before Yahweh. (18) Since its blood was not brought inside the Holy Place, you certainly should have eaten the meat in the sanctuary area, just as I commanded.” (19) Aaron answered Moses, “Look, today they presented their purification offering and their burnt offering before Yahweh, and yet such terrible things have happened to me! If I had eaten the purification offering today, would that have been pleasing in Yahweh’s sight?”
  - *After:* (17) “Why didn’t you eat the purification offering in the sanctuary area? It is most holy, given to you to bear the community’s guilt and make atonement for them before Yahweh. (18) Since its blood wasn’t brought inside the Holy Place, you certainly should have eaten it in the sanctuary area, just as I commanded.” (19) Aaron answered Moses, “Look, today they presented their purification offering and burnt offering before Yahweh, yet such terrible things have happened to me! If I had eaten the purification offering today, would Yahweh have been pleased?”

---

## Section 4: Verifier & Gate Results

| Check | Result |
| --- | --- |
| Non-`dynamic` SHA-256 parity | PASS (`ee16f85409108f0dc80dcf9c4541fbd5b9e19e4acee31d9faa797d96db64b0a7`) |
| `export_bible.audit_ot_chapter("LEV", ch, src, tr)` | PASS (`errs=[], warns=[]` on all 10 chapters) |
| OT Ratio Band `[0.85, 4.20]` | PASS (`0.97` – `3.14`) |
| `Yahweh` Lock (`H3068`/`H3069`) | PASS (`0` missing) |
| No all-caps `LORD` | PASS (`0`) |
| Outer `“ ”` / Nested `‘ ’` Quote Balance | PASS (balanced across all 10 chapters) |
| Straight ASCII quotes (`'`/`"`) | PASS (`0`) |
| Single brackets `[...]` | PASS (`0`) |
| Markdown italics (`*`/`_`) | PASS (`0`) |
| Unicode NFC clean | PASS (`True` on all 10 chapters) |
| Poetry `\n` parity | PASS (0 `is_poetry: true` verses in LEV 1–10) |
| Sacrificial category consistency | PASS (`purification offering` unified across chs. 4–10; `burnt offering`, `grain offering`, `fellowship offering`, `reparation offering`, `food offering`, `pleasing aroma`, `special offering`, `without defect`, `community`, `assembly` all aligned with `PENTATEUCH_glossary.json`) |
| Semicolons (`;`) / Em-dashes (`—`) / Sentences `>=32w` | PASS (`0` / `0` / `0`) |
| JSON formatting | PASS (UTF-8, `ensure_ascii=False, indent=2`, trailing newline) |

*(Note: During initial verification, `LEV 7:34` triggered a single-quote balance error because the plural possessive `Israelites’` was parsed by the audit regex as an unmatched closing `’`. Rewriting `from the Israelites’ fellowship sacrifices` to `from the fellowship sacrifices of the Israelites` in both `7:34` and `10:14` resolved the error cleanly while improving rhythm.)*

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
| --- | --- | --- | --- | --- |
| LEV 1:3 | so that it will be accepted on his behalf before Yahweh | לִרְצֹנוֹ לִפְנֵי יְהוָה | of his own free will before Yahweh | `רָצוֹן` supports both “for acceptance” (matching LXX `δεκτὸν αὐτῷ` and v. 4) and “voluntarily.” |
| LEV 1:9 | a food offering with a pleasing aroma to Yahweh | אִשֵּׁה רֵיחַ־נִיחוֹחַ לַיהוָה | a gift offering with a soothing aroma to Yahweh | Current ODV follows locked `PENTATEUCH_glossary.json` terms (`food offering`, `pleasing aroma`). |
| LEV 2:13 | the salt of the covenant of your God | מֶלַח בְּרִית אֱלֹהֶיךָ | your God’s covenant salt | Literal genitive chain preserves solemn covenant cadence. |
| LEV 5:6 | his penalty … as a purification offering | אֲשָׁמוֹ … לְחַטָּאת | his guilt-penalty … as a sin offering | `אֲשָׁמוֹ` here designates the reparation-penalty, distinct from the ram `אָשָׁם` (`reparation offering`) in 5:15–25. |
| LEV 7:18 | tainted meat | פִּגּוּל | desecrated meat / foul sacrifice | Rare cultic noun (4× OT) denoting ritually spoiled sacrificial flesh. |
| LEV 10:1 | unauthorized fire | אֵשׁ זָרָה | strange fire / profane fire | Literally “alien/foreign fire,” contrasting with prescribed ritual fire (cf. Exod 30:9). |
| LEV 10:3 | Among those who approach me, I will show myself holy | בִּקְרֹבַי אֶקָּדֵשׁ | Among those near me, I will be treated as holy | Niphal `אֶקָּדֵשׁ` can carry either reflexive (“show myself holy”) or passive force. |
| LEV 10:19 | would Yahweh have been pleased? | הַיִּיטַב בְּעֵינֵי יְהוָה | would that have been right in Yahweh’s eyes? | `יָטַב בְּעֵינֵי` idiomatically covers both approval and moral/ritual propriety. |

---

## Note-vs.-ODV Flags

- **LEV 1:17:** The `exegetical_note` glosses `לֹא יַבְדִּיל` with the locked lexical lemma sense `‘separate / sever’`; ODV reads `without splitting it in two` for natural clarity (meaning identical; no factual contradiction).
- **LEV 7:30, 8:27, 8:29 (vs. 9:21, 10:15):** Notes discuss `תְּנוּפָה` (`wave offering / presentation offering` in OLV, `special offering / elevation offering` in ODV). ODV uses `wave … as a special offering` in 9:21 and 10:15 while using `presenting/presented … as a special offering` in 7:30, 8:27, and 8:29. Both match the glossary; noted here for awareness only.
- **All other `exegetical_note` references to ODV wording (`1:1, 1:9, 3:3, 3:5, 4:3, 4:13, 4:15, 5:6, 5:13, 5:15, 6:18, 7:1, 7:11, 8:2, 8:3, 8:9, 8:13, 8:24, 9:2, 10:1, 10:16, 10:18, 10:19`):** Aligned with polished ODV (and harmonizing `LEV 5:6–12` to `purification offering` resolved the prior mismatch with the `LEV 5:13` note).
