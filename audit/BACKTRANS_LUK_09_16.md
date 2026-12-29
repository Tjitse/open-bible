# Wave C: Two-Stage Blind Back-Translation Audit — Luke 9–16 (`LUK 9–16`)

- **Scope:** `c:\documentary\open-bible\translations\nt\LUK\ch_09.json` – `ch_16.json` (350 verses, 700 `OLV`/`ODV` tier entries)
- **Method:** Strict Two-Stage Blind Protocol
  1. **Stage 1 (Blind):** Extracted and read *only* `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 8 chapters without consulting `data/nt/LUK/`, `analytical` (`OAV`), `exegetical_note`, `CHARTER.md`, or `glossary_synoptics_acts.json`. Ran mechanical scans for doubled words, straight quotes, single brackets, curly-quote balance, markdown artifacts, contractions, archaisms, and internal lexical drift.
  2. **Stage 2 (Greek Verification & Surgical Fixes):** Verified all Stage 1 flags against raw SR-GNT Greek tokens, Byzantine diffs, `OAV`, `exegetical_note`, `CHARTER.md`, and `glossary_synoptics_acts.json`, plus ran a global length-ratio outlier scan (catching omitted clauses), glossary compliance audit, Rule 1 historical-present scan, and `exegetical_note` hygiene scan.
- **Total Exact Surgical Edits Applied:** **20** (18 `OLV`, 2 `ODV`)
  - *By chapter:* `LUK 09`: 0 | `LUK 10`: 1 | `LUK 11`: 4 | `LUK 12`: 7 | `LUK 13`: 2 | `LUK 14`: 1 | `LUK 15`: 2 | `LUK 16`: 3
- **`export_nt.audit_chapter` Verification (`LUK 09–16`):** **0 errors, 0 warnings**

---

## Critical Catches Highlight

1. **`LUK 12:48` `OLV` (Omitted Clause):** The entire opening Greek clause (`ὁ δὲ μὴ γνοὺς, ποιήσας δὲ ἄξια πληγῶν, δαρήσεται ὀλίγας.`) was missing from `OLV`. Confirmed as the *only* omitted clause across all 350 verses via length-ratio outlier screening. Restored cleanly and paired with `12:47`.
2. **`LUK 12:47` `OLV` (Doubled Word):** Fixed jarring doubled word `"will will"` (`act according to his will will receive a severe beating;`) and aligned `δαρήσεται πολλάς` / `ὀλίγας` cleanly across vv. 47–48 without echoing NRSV `"severe beating / light beating"`.
3. **`LUK 11:17` `OLV` (Synoptic Harmonization):** Restored Luke’s distinctive `οἶκος ἐπὶ οἶκον πίπτει` (`and house falls upon house.`) in place of the Matthean/Markan harmonization `and a divided household falls.`.
4. **`LUK 16:9` & `16:11` `OLV` (Dropped Moral Modifier):** Restored the dropped `τῆς ἀδικίας` / `ἀδίκῳ` modifier (`wealth of injustice` / `unjust wealth`) that had been flattened to neutral `"worldly wealth"`, restoring the lexical chain with `16:10` (`unjust`, `ἄδικος`) while avoiding ESV/NIV/NRSV echoes.

---

## Complete Itemized Surgical Fixes (20)

| # | Ref | Tier | Before | After | Greek & Charter Rationale |
|---|---|---|---|---|---|
| 1 | `LUK 10:35` | `OLV` | `On the morrow he drew out two denarii` | `The next day he drew out two denarii` | Removes archaic `morrow` (one of only three archaisms in `LUK 9–16`); faithful to `τῇ αὔριον`. |
| 2 | `LUK 11:17` | `OLV` | `and a divided household falls.` | `and house falls upon house.` | Restores Luke’s distinctive idiom `οἶκος ἐπὶ οἶκον πίπτει`, replacing over-harmonization to Matt 12:25 / Mark 3:25. |
| 3 | `LUK 11:19` | `OLV` | `by whom do your own followers cast them out?` | `by whom do your own sons cast them out?` | Restores literal Semitic idiom `οἱ υἱοὶ ὑμῶν` in formal-equivalence `OLV` (matching `OAV` and `exegetical_note`). |
| 4 | `LUK 11:28` | `OLV` | `‘Nay rather, blessed are those who hear God’s word and guard it!’` | `‘Rather, blessed indeed are those who hear God’s word and guard it!’` | Removes archaic `Nay` while preserving corrective/escalating particle `Μενοῦν` (and avoiding ESV/NIV/NRSV `"Blessed rather"`). |
| 5 | `LUK 11:41` | `OLV` | `give as charity what is within,` | `give as alms what is within,` | Aligns `ἐλεημοσύνη` internally with `LUK 12:33` (`give alms`) and `OAV`. |
| 6 | `LUK 12:6` | `ODV` | `Aren’t five sparrows sold for two tiny copper coins?` | `Are not five sparrows sold for two tiny copper coins?` | Removes the sole contraction across all 700 tier entries in `LUK 9–16` for uniform register. |
| 7 | `LUK 12:19` | `OLV` | `relax, eat, drink, be merry!”` | `relax, eat, drink, celebrate!”` | Aligns `εὐφραίνω` (`εὐφραίνου`) with `15:23, 24, 29, 32` (`celebrate`) and removes KJV/ESV/NRSV cliché `"eat, drink, be merry"`. |
| 8 | `LUK 12:35` | `OLV` | `Keep your garments tucked in for action and your lamps burning,` | `Keep your robes tied up for action and your lamps burning,` | Establishes explicit `περιζώννυμι` verbal link paired with `12:37`. |
| 9 | `LUK 12:37` | `OLV` | `he will gird himself, have them recline at table,` | `he will tie up his robe, have them recline at table,` | Removes archaic `gird` and preserves the deliberate `περιζώσεται` echo back to `12:35`. |
| 10 | `LUK 12:47` | `OLV` | `act according to his will will receive a severe beating;` | `act according to it will be struck with many lashes;` | Eliminates doubled word `"will will"` and renders `δαρήσεται πολλάς` cleanly without echoing NRSV `"severe beating"`. |
| 11 | `LUK 12:48` | `OLV` | `To whomever much was given, much will be sought in return; and to whomever much was entrusted, even more will be asked.` | `while the one who did not know, yet did things deserving blows, will be struck with few. To whomever much was given, much will be sought in return; and to whomever much was entrusted, even more will be asked.` | Restores entire omitted Greek clause `ὁ δὲ μὴ γνοὺς, ποιήσας δὲ ἄξια πληγῶν, δαρήσεται ὀλίγας.` seamlessly continuing `12:47`’s semicolon. |
| 12 | `LUK 12:50` | `OLV` | `A baptism awaits me to undergo, and how distressed I am until it is fulfilled!` | `Yet I have a baptism to undergo, and how distressed I am until it is fulfilled!` | Restores dropped conjunction `δέ` and resolves awkward phrasing (`Βάπτισμα δὲ ἔχω βαπτισθῆναι`). |
| 13 | `LUK 13:21` | `OLV` | `It is like yeast that a woman took and worked into three measures of flour until all of it was leavened.` | `It is like leaven that a woman took and worked into three measures of flour until all of it was leavened.` | Fixes internal drift vs `12:1` (`leaven`) and restores cognate echo `ζύμῃ ... ἐζυμώθη` inside the same verse. |
| 14 | `LUK 13:35` | `ODV` | `Look—your house is left abandoned to you.` | `Look—your house is left to you.` | Removes `"abandoned"` to prevent unintended echo of Matthean/Byzantine `ἔρημος` (absent from SR-GNT). |
| 15 | `LUK 14:33` | `OLV` | `who refuses to relinquish all you own cannot be my disciple.` | `who refuses to relinquish all he owns cannot be my disciple.` | Fixes 3rd→2nd person mismatch; matches Greek `τοῖς ἑαυτοῦ ὑπάρχουσιν` and `14:26–27` (`his own`). |
| 16 | `LUK 15:29` | `OLV` | `For all these years I have slaved for you` | `For all these years I have been slaving for you` | Restores progressive-present aspect of `τοσαῦτα ἔτη δουλεύω σοι` (ongoing resentment). |
| 17 | `LUK 15:32` | `OLV` | `because this brother of yours was dead and has returned to life;` | `because this brother of yours was dead and came to life;` | Respects SR-GNT simplex aorist `ἔζησεν` rather than harmonizing to Byzantine `ἀνέζησεν` from v. 24. |
| 18 | `LUK 16:9` | `OLV` | `use worldly wealth to make friends for yourselves,` | `use the wealth of injustice to make friends for yourselves,` | Restores dropped `τῆς ἀδικίας` modifier (`μαμωνᾶ τῆς ἀδικίας`), links with `16:10–11`, and avoids ESV/NIV/NRSV echoes. |
| 19 | `LUK 16:11` | `OLV` | `faithful with worldly wealth, who will entrust true riches to you?` | `faithful with unjust wealth, who will entrust true riches to you?` | Restores dropped `ἀδίκῳ` modifier (`τῷ ἀδίκῳ μαμωνᾷ`), matching `16:10` (`unjust`, `ἄδικος`). |
| 20 | `LUK 16:19` | `OLV` | `dressed in royal purple and fine linen,` | `dressed in purple and fine linen,` | Removes ungrounded adjective `"royal"` not present in Greek `πορφύραν`. |

---

## Locked Pass B Strings & Doctrinal/Textual Constraints

| Constraint | Status | Verification |
|---|---|---|
| `LUK 11:10` `OLV` | **LOCKED — VERBATIM MATCH** | `For everyone who asks receives, and the one who seeks finds, and to the one who knocks it will be opened.` |
| `LUK 11:32` `OLV` | **LOCKED — VERBATIM MATCH** | `The men of Nineveh will rise up at the judgment with this generation and condemn it, because they repented at Jonah’s proclamation—and behold, something greater than Jonah is here!` |
| `LUK 12:43` `OLV` | **LOCKED — VERBATIM MATCH** | `Blessed is that slave whom his master finds doing so when he returns!` |
| `LUK 10:15` & `16:23` (`ᾅδης`) | **VERIFIED** | *Hades* retained in both `OLV` and `ODV`; zero occurrences of *hell*. |
| `LUK 12:5` (`γέεννα`) | **VERIFIED** | *Gehenna* retained in both `OLV` and `ODV`; zero occurrences of *hell*. |
| `LUK 10:1, 17` (`ἑβδομήκοντα δύο`) | **VERIFIED** | *seventy-two* retained per SR-GNT. |
| `LUK 11:2–4` (Lord’s Prayer) | **VERIFIED** | Unharmonized shorter Lukan form retained per SR-GNT (no Matthean expansions). |
| `LUK 14:5` (`υἱὸς ἢ βοῦς`) | **VERIFIED** | *son or your ox* (`OLV`) / *son or an ox* (`ODV`) retained per SR-GNT. |
| Rule 1 (historical presents in `OLV`) | **VERIFIED** | Past tense maintained across all `OLV` narrative frames (`16:7` `Λέγει` → `told`; `16:23` `ὁρᾷ` → `saw`). |
| `glossary_synoptics_acts.json` | **VERIFIED** | Zero violations across `ἱερόν`/`ναός`, `βασιλεία`, `εὐθύς`/`εὐθέως`, `δεῖ`, `ἰδού`, `υἱὸς τοῦ ἀνθρώπου`, `Πνεῦμα Ἅγιον`, `δοῦλος` = *slave*, `διδάσκαλος`/`ἐπιστάτης`, `Σατανᾶς`/`διάβολος`, `ἀμήν`, `μαρτυρέω`, `γραμματεύς`. |
| `exegetical_note` hygiene | **VERIFIED** | Zero stray markdown `*italic*` spans; zero ASCII `P##` papyrus sigla (all Unicode superscript `𝔓⁴⁵`, `𝔓⁷⁵`); all authentic manuscript asterisks (`ℵ*`, `B*`, `C*`, `D*`) preserved. |

---

## Automated Verification Results (`export_nt.audit_chapter`)

```text
LUK 09 -> ([], [])
LUK 10 -> ([], [])
LUK 11 -> ([], [])
LUK 12 -> ([], [])
LUK 13 -> ([], [])
LUK 14 -> ([], [])
LUK 15 -> ([], [])
LUK 16 -> ([], [])
TOTAL: 0 errors, 0 warnings
```

Post-fix mechanical checks:
- Doubled words: **0**
- Straight ASCII quotes (`"` / `'`): **0**
- Single `[...]` brackets in `OLV`/`ODV`: **0**
- Chapter-level curly single & double quote balance (`LUK 09–16`, `OLV` & `ODV`): **16/16 OK**
