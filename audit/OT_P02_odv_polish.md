# Audit Report: Batch P02 — Genesis 11–20 (`ODV` Polish)

- **Scope:** `json/ot/GEN/ch_11.json` through `ch_20.json` (10 chapters, 247 verses)
- **Modified Field:** `dynamic` (`ODV`) ONLY
- **Division Glossary:** `reader\data\PENTATEUCH_glossary.json`
- **Source Hebrew:** `data\ot\GEN\ch_11.json`–`ch_20.json`
- **Verifier:** `export_bible.audit_ot_chapter("GEN", ch, src, tr)`

## 1. Before / After Non-`dynamic` SHA-256

All non-`dynamic` keys (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata, verse ordering) were hashed deterministically with `json.dumps(..., ensure_ascii=False, sort_keys=True)` across `ch_11.json`–`ch_20.json`:

- **Before:** `edf454839ff0aa04bc4d23d56ab950e1d47f38a5dd8a7c59d52c29c76f7b8c08`
- **After:**  `edf454839ff0aa04bc4d23d56ab950e1d47f38a5dd8a7c59d52c29c76f7b8c08`
- **Result:** **100% IDENTICAL** (0 non-`dynamic` bytes altered)

## 2. Per-Chapter Quantitative Metrics

| Chapter | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs Before | `;` (bef→aft) | `—` (bef→aft) | `≥32w` (bef→aft) | Ratio Range | Quotes `“/”` | Audit (`err/warn`) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| GEN 11 | 32 | 568 | 623 | 490 | -78 | -133 | 1 → 0 | 2 → 0 | 1 → 0 | 0.88–2.00 | 4/4 | 0/0 |
| GEN 12 | 20 | 487 | 481 | 419 | -68 | -62 | 2 → 0 | 1 → 0 | 0 → 0 | 1.00–2.78 | 5/5 | 0/0 |
| GEN 13 | 18 | 399 | 438 | 335 | -64 | -103 | 1 → 0 | 3 → 0 | 0 → 0 | 1.00–2.38 | 2/2 | 0/0 |
| GEN 14 | 24 | 577 | 613 | 503 | -74 | -110 | 2 → 0 | 7 → 0 | 1 → 0 | 1.15–2.00 | 3/3 | 0/0 |
| GEN 15 | 21 | 425 | 443 | 391 | -34 | -52 | 3 → 0 | 2 → 0 | 2 → 0 | 1.00–2.25 | 10/10 | 0/0 |
| GEN 16 | 16 | 398 | 413 | 345 | -53 | -68 | 3 → 0 | 4 → 0 | 1 → 0 | 0.91–2.07 | 10/10 | 0/0 |
| GEN 17 | 27 | 622 | 630 | 549 | -73 | -81 | 7 → 0 | 5 → 0 | 4 → 0 | 0.97–2.36 | 7/7 | 0/0 |
| GEN 18 | 33 | 805 | 844 | 699 | -106 | -145 | 0 → 0 | 3 → 0 | 1 → 0 | 1.20–2.10 | 33/33 | 0/0 |
| GEN 19 | 38 | 1016 | 1015 | 831 | -185 | -184 | 4 → 0 | 7 → 0 | 1 → 0 | 1.00–2.33 | 18/18 | 0/0 |
| GEN 20 | 18 | 494 | 485 | 392 | -102 | -93 | 1 → 0 | 3 → 0 | 1 → 0 | 0.93–1.75 | 11/11 | 0/0 |
| **Total** | **247** | **5791** | **5985** | **4954** | **-837** | **-1031** | **24 → 0** | **37 → 0** | **12 → 0** | **0.88–2.78** | **balanced** | **0/0** |

- Net change vs `OLV`: **-837 words (-14.5%)** — every single chapter is tighter and crisper than `OLV`.
- Net change vs baseline `ODV`: **-1,031 words (-17.2%)**.
- Two stray closing double quotes introduced during drafting in `GEN 17:11` and `17:19` were caught by `export_bible.audit_ot_chapter` and fixed before final sign-off; all continuing divine speeches close cleanly at `17:14` and `17:21`.

## 3. Notable Before / After Samples

- **GEN 11:4** *(Split long sentence, removed em-dash & filler `lasting`, added natural dialogue contractions)*
  - Before: “Come on!” they said. “Let us build ourselves a city with a tower reaching up to the sky, and make a lasting name for ourselves—otherwise we will be scattered over the whole earth.”
  - After: “Come,” they said, “let’s build a city with a tower reaching the sky, and make a name for ourselves. Otherwise we’ll be scattered over the whole earth.”
- **GEN 12:2** *(Preserved Abrahamic covenant promise faithfully while removing semicolon)*
  - Before: I will turn you into a great nation, bless you, and give you a renowned name; you will be a source of blessing.
  - After: I will make you into a great nation. I will bless you and make your name great. You will be a blessing.
- **GEN 12:18** *(Natural contractions in Pharaoh’s confronted dialogue)*
  - Before: So Pharaoh summoned Abram and demanded, “What have you done to me? Why did you not tell me she is your wife?
  - After: So Pharaoh summoned Abram. “What have you done to me?” he demanded. “Why didn’t you tell me she’s your wife?
- **GEN 13:2** *(Trimmed filler `extraordinarily` and `vast`)*
  - Before: Abram had become extraordinarily wealthy, owning vast herds of livestock as well as silver and gold.
  - After: Abram was very wealthy in livestock, silver, and gold.
- **GEN 14:23** *(Removed em-dash, kept Abram’s solemn oath dignified & uncontracted)*
  - Before: that I will not accept a single thread or sandal strap—nothing at all that belongs to you—so you can never claim, ‘I am the one who made Abram rich.’
  - After: that I will not take a thread or sandal strap, nothing that belongs to you. That way you can never say, ‘I made Abram rich.’
- **GEN 15:6** *(NT-quoted anchor preserved verbatim)*
  - Before: Abram believed Yahweh, and Yahweh credited it to him as righteousness.
  - After: Abram believed Yahweh, and Yahweh credited it to him as righteousness.
- **GEN 15:13** *(Split long sentence, removed semicolon)*
  - Before: Then he said to Abram, “Know for certain that your descendants will live as foreigners in a land that does not belong to them; they will be enslaved and mistreated there for four hundred years.
  - After: Then he said to Abram, “Know for certain that your descendants will live as foreigners in another land. They will be enslaved and mistreated for four hundred years.
- **GEN 16:14** *(Removed inline interpretive gloss (`the Well of the Living One Who Sees Me`), em-dash & semicolon)*
  - Before: That is why the well was named Beer-lahai-roi—the Well of the Living One Who Sees Me; it still lies between Kadesh and Bered.
  - After: That is why the well was called Beer-lahai-roi. It still lies between Kadesh and Bered.
- **GEN 17:19** *(Removed em-dash & stray closing quote, split long divine oracle cleanly, uncontracted)*
  - Before: God replied, “No—your wife Sarah herself will bear you a son, and you are to name him Isaac. I will establish my covenant with him as an everlasting covenant for his descendants after him.
  - After: God replied, “No. Your wife Sarah will bear you a son, and you will name him Isaac. I will establish my covenant with him as an everlasting covenant for his descendants after him.
- **GEN 18:19** *(Dropped stiff `For ` opener, split long sentence)*
  - Before: For I have chosen him so that he will direct his children and his household after him to keep the way of Yahweh by doing righteousness and justice, so that Yahweh may fulfill for Abraham everything he has promised him.”
  - After: I have chosen him to direct his children and household after him to keep the way of Yahweh, doing righteousness and justice. Then Yahweh will fulfill everything he promised Abraham.”
- **GEN 19:19** *(Kept `steadfast love` per note, natural contraction in Lot’s urgent plea)*
  - Before: You have already shown your servant such favor and demonstrated great steadfast love by saving my life. But I cannot make it all the way to the hills before the disaster catches up with me and kills me.
  - After: You have already shown me favor and great steadfast love by saving my life. But I can’t reach the hills before disaster overtakes and kills me.
- **GEN 20:18** *(Dropped stiff `For ` opener & filler `completely`, kept `Yahweh`)*
  - Before: For Yahweh had completely closed the wombs of all the women in Abimelech’s household because of Abraham’s wife Sarah.
  - After: Yahweh had closed every womb in Abimelech’s household because of Abraham’s wife Sarah.

## 4. Verifier & Gate Results

| Check | Requirement | Result |
|---|---|---|
| Non-`dynamic` SHA-256 | 100% identical before/after | PASS (`edf45483...8c08`) |
| `export_bible.audit_ot_chapter` | `errs=[], warns=[]` on all 10 chapters | PASS (0 errors, 0 warnings) |
| Divine Name Lock (`H3068`/`H3069`) | Every verse contains `Yahweh` | PASS (45/45 verses contain `Yahweh`, 0 missing) |
| No all-caps `LORD` | `0` occurrences | PASS (`0`) |
| OT Ratio Band | Strictly within `[0.85, 4.20]` | PASS (`0.88–2.78`) |
| Semicolons (`;`) | `0` target | PASS (`0`, down from `24`) |
| Em-dashes (`—`) | `0` target | PASS (`0`, down from `37`) |
| Long sentences (`≥32` words) | `0` target | PASS (`0`, down from `12`) |
| Poetry `\n` parity (`is_poetry: true`) | Exact match with `literary` | PASS (`0` mismatches; `GEN 14:19–20` exact 2/2 newlines) |
| Curly quote balance & nesting | Outer `“ ”`, nested `‘ ’`, balanced | PASS (all 10 chapters stack-verified; `GEN 20:13` triple-nested `“...‘...“...”’”` balanced) |
| Straight ASCII quotes (`"` / `'`) | `0` | PASS (`0`) |
| Single brackets (`[...]`) | `0` | PASS (`0`) |
| Markdown italics (`*` / `_`) | `0` | PASS (`0`) |
| Unicode NFC | 100% clean | PASS (`0` non-NFC verses) |
| Contractions discipline | Conversational human dialogue ONLY | PASS (all contractions audited; 0 in narrative, divine/angelic speech, covenants, prayers, poetry, genealogies) |
| Anchor passages preserved | `12:1–3`, `15:6`, `17`, `19` faithful | PASS (`15:6` verbatim; `14:19/22` `God Most High` / `Creator of heaven and earth`; `15:2/8` `Sovereign Yahweh`; `17:1` `God Almighty` / `blameless`; `19:5` plain sense) |
| UTF-8 JSON formatting | `indent=2`, `ensure_ascii=False`, trailing `\n` | PASS |

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| GEN 11:2 | migrated eastward | מִקֶּדֶם | migrated from the east | Ambiguous ablative vs. directional preposition; `eastward` matches `OLV`-distinction documented in the `11:2` note and echoes eastward drift from Eden (3:24; 4:16). |
| GEN 12:3 | will be blessed | וְנִבְרְכוּ בְךָ | will bless themselves / find blessing | Niphal of `בָּרַךְ` can read passive (`be blessed`, matching LXX/Gal 3:8/Acts 3:25) or reflexive (`bless themselves` by invoking Abram’s name, cf. 22:18 Hithpael). |
| GEN 14:19 | Creator of heaven and earth | קֹנֵה שָׁמַיִם וָאָרֶץ | Possessor / Maker of heaven and earth | `קָנָה` spans both `acquire/own` (`OAV`) and `create/beget` (Swete LXX `ὃς ἔκτισεν`, `OLV`/`ODV` note). |
| GEN 15:2 | heir to my household is Eliezer of Damascus | וּבֶן־מֶשֶׁק בֵּיתִי הוּא דַּמֶּשֶׂק אֱלִיעֶזֶר | son of Masek, my household slave, this Damascus Eliezer | Hapax `מֶשֶׁק` forms an assonant pun on `דַּמֶּשֶׂק`; `OLV`/`ODV` follow contextual sense (`heir/steward`) rather than LXX’s proper-name rendering. |
| GEN 16:13 | seen the One who sees me, and lived! | רָאִיתִי אַחֲרֵי רֹאִי | looked after the back of the One who sees me | Elliptical idiom `רָאִיתִי אַחֲרֵי` can be taken spatially (glimpsing the retreating back, cf. Exod 33:23) or temporally/elliptically (`continued to live after seeing`). |
| GEN 20:16 | clears your name before everyone with you | כְּסוּת עֵינַיִם לְכֹל אֲשֶׁר אִתָּךְ | serves as a covering of the eyes / hush-money vindication | Idiomatic `covering of the eyes` functions legally as public restitution proving Sarah’s honor before Abimelech’s court. |

## Note-vs.-ODV Flags

1. **GEN 19:19 (`חֶסֶד`, H2617a):** The `exegetical_note` explicitly states: *“always translate H2617a per locked Pentateuch glossary (‘steadfast-love [kindness]’ in OAV, ‘steadfast love’ in OLV/ODV...”*. However, `PENTATEUCH_glossary.json` currently lists `dynamic` for `H2617` as `"unfailing love / covenant loyalty / kindness"`. To avoid breaking the note’s explicit quotation, `ODV` retains **`steadfast love`** at `GEN 19:19` (while `GEN 20:13` keeps `loyal kindness`). Aligning either the glossary entry or the `19:19` note wording is recommended in a future note/glossary pass.
2. **GEN 16:14 (inline gloss removed):** Prior `ODV` contained the inline interpretive gloss `Beer-lahai-roi—the Well of the Living One Who Sees Me;`, which was tightened to `Beer-lahai-roi.` per Charter rule against inline interpretive glosses in `ODV`. No `exegetical_note` contradicts this change, and the meaning remains available in the apparatus if desired.
