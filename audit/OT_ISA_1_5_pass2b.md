# Pass 2B Literary / Clean-Room Audit Report — Isaiah (`ISA`) 1–5

- **Scope:** `ISA 1–5` (`5` chapters, `115` verses, `1,336` WLC/OSHB tokens)
- **Auditor:** Pass 2B Literary / Clean-Room Auditor (`auditor_model` intentionally left `""` for Pass 3)
- **Governance:** `CHARTER.md` v2.0, `data/ot/glossary_major_prophets.json`, `data/ot/ISA/brief_ISA.md`
- **Focus:** Clean-room de-echoing of modern commercial phrasings (KJV/ESV/NIV/BSB) in `OLV`, prophetic poetic cadence, internal motif consistency, and full preservation of Pass 2A fixes and Hard Locks.

---

## 1. Automated Gate & Hard-Lock Verification

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("ISA", ch, src, tr)` (`ch 1–5`) | **`([], [])` on all `5/5` chapters** |
| `verify_major_prophets.py` (`ISA 1–5` scoped) | **`0` non-auditor errors, `0` warnings** (`5/5` intentional `missing auditor_model`) |
| `auditor_model` | **`""`** on all `5/5` chapters (preserved for Pass 3) |
| Prose vs. poetry & `\n` parity | `2` prose vv (`1:1, 2:1`, `0` `\n`) + `113` poetic vv (exact `\n` parity across `OAV`/`OLV`/`ODV`) |
| Divine Name parity (`H3068`/`H3069`) | `H3068=33` + `H3069=1` (`3:15`) → **`OAV YHWH=34`, `OLV Yahweh=34`, `ODV Yahweh=34`**, `0` all-caps `LORD` |
| Compound `אֲדֹנָי יְהוִה` (`3:15`) | **PASS** (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) |
| `ISA 5:14` `Sheol` (`H7585`) | **PASS** (`Sheol` across all `3` tiers; `0` *hell*/*grave*) |
| Pass 2A fixes preserved | **PASS**: `5:10` `ODV` `ten sacks ... a single sack`; `5:26` `OLV` `nations far away`; `1:6, 1:29, 3:17, 5:9, 5:29` notes untouched |
| *Ketiv/Qere* (`3/3`: `3:15, 3:16, 5:29`) | **PASS** (primary tiers follow *Qere*; all `3` notes intact) |
| `ISA 2:22` Swete `LXX-B` blank note | **PASS** (`absent from Swete` / `Codex Vaticanus` intact) |
| Word ratios (`[0.85, 4.20]`) | **PASS** (observed span `[1.50, 3.60]` across `115` vv × `3` tiers) |
| Typography & hygiene | `0` ASCII quotes, balanced curly quotes, `0` `behold`, `0` `shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language |

---

## 2. Clean-Room & Poetic-Craft Summary (`65` Surgical `OLV` Edits)

- **Chapters edited:** `ch_01.json` (`16`), `ch_02.json` (`15`), `ch_03.json` (`8`), `ch_04.json` (`5`), `ch_05.json` (`21`). **`OAV`, `ODV`, and all `exegetical_note` entries left intact** (verified crisp, idiomatic, and source-faithful).
- **Typo caught & fixed during self-check:** `5:18` `OLV` `drugging sin` → `dragging sin`.
- **Internal Motif Harmonizations:**
  - `1:2 ↔ 1:10` (`שִׁמְעוּ … הַאֲזִינִי/ו`): **`Listen … pay heed`** inclusio.
  - `1:4 ↔ 5:24` (`נָאַץ`): **`scorned`** aligned across both indictments.
  - `1:8 ↔ 4:6` (`סֻכָּה`): **`booth`** restored in `4:6` `OLV` to illuminate the shelter-reversal inclusio.
  - `1:21 ↔ 1:26` (`קִרְיָה נֶאֱמָנָה`): **`faithful city` / `Faithful City`** preserved.
  - `2:9, 2:11, 2:17, 5:15` (`שָׁחַח`/`שָׁפֵל`): chiastic pairing **`bow(s/ed) down`** ↔ **`laid low`** (and `Yahweh alone will stand exalted / on that day` in `2:11, 2:17`).
  - `2:10, 2:19, 2:21`: unified refrain **`away from the dread of Yahweh / and the radiance of his majesty`**, plus **`when he rises to strike the earth with terror`** (`2:19, 2:21`).
  - `2:12–14`: harmonized **`lofty` / `raised high`**.
  - `3:24 ↔ 5:24` (`מַק`): **`rot`** aligned in both verses.
  - `5:2, 5:4, 5:7` (`קָוָה`): **`hoped`** callback driving the Vineyard Song climax.

---

## 3. Itemized `OLV` Edits Applied

| Ch | Verses Edited | Key Clean-Room / Poetic Changes |
|---|---|---|
| **1** (`16`) | `1:2, 3, 4, 5, 6, 10, 11, 12, 13, 16, 17, 18, 21, 23, 25, 26` | De-echoed KJV/ESV/NIV in **`1:2–4`** (*Listen… pay heed*; *nurtured and lifted high*; *knows the one who owns it… fails to discern*; *bowed under iniquity / lineage of evildoers / children who work ruin / scorned… turned backward, estranged*), `1:5–6` (*entire head is ailing… whole heart languishes*; *no wholeness can be found*), `1:10` (*Listen… pay heed*), `1:11–13` (*What worth to me is the abundance… sated*; *an abomination to me is incense!*), `1:16–17` (*purify yourselves… restrain the ruthless… take up the widow’s suit*), **`1:18`** (*settle our dispute… bright as scarlet / like snow they will grow white / redden like crimson dye / like wool they will become*), `1:21` (*How she has turned harlot, that faithful city!*), `1:23, 25–26` (*chases after rewards*; *refine… purge away*; *as in former times… at the outset*). |
| **2** (`15`) | `2:2, 3, 4, 7, 8, 9, 10, 11, 12, 13, 14, 17, 19, 21, 22` | De-echoed ESV/NRSV/KJV in **`2:2–4`** (*At the end of the days… stand firm at the summit… exalted high*; *climb to Yahweh’s mountain… walk his paths / issue from Zion*; *render judgment… adjudicate… hammer their swords into plowshares… pruning knives / No nation will lift sword against nation, nor will they train for war again*), `2:7–8` (*brims* triplet; *bow low… crafted*), `2:9, 11, 17` chiastic humbling refrain, `2:10, 19, 21` (*Retreat into the rock… dread of Yahweh / radiance of his majesty / strike the earth with terror*), `2:12–14` (*day belongs to Yahweh of hosts… raised high*), `2:22` (*for what value are they worth?*). |
| **3** (`8`) | `3:1, 8, 9, 10, 11, 14, 15, 24` | `3:1` de-echoed & cured triple *supply* (*every prop and pillar—every store of bread and every store of water*), `3:8–9` (*collapsed… defying the eyes of his glory*; *Woe to their very lives*), `3:10–11` (*Declare to the righteous that good awaits them*; *calamity awaits him!*), `3:14` (*enters the court against*), `3:15` (*What right is yours to crush my people…* keeping **`declares the Lord Yahweh of hosts`**), `3:24` (*rot… braided hair… stately robe… a brand instead of beauty!*). |
| **4** (`5`) | `4:1, 2, 4, 5, 6` | `4:1` (*only let your name be spoken over us*), `4:2` (*Branch of Yahweh… Israel’s escaped remnant*), `4:4` (*washed the filth from Zion’s daughters… bloodguilt… spirit of consuming fire*), `4:5` (*cloud and smoke by day… glow of a blazing fire… canopy will shelter*), `4:6` (**`booth`** restored to mirror `1:8` + *downpour and rain*). |
| **5** (`21`) | `5:1, 2, 3, 4, 5, 6, 7, 8, 11, 14, 15, 16, 18, 20, 21, 23, 24, 25, 27, 28, 30` | De-echoed Vineyard Song **`5:1–7`** (*hill crest rich with oil*; *choice red vines… hoped… stinking wild grapes*; *dweller of Jerusalem and citizen of Judah*; *strip off its hedge… breach its stone wall*; *turn it into ruin… charge the clouds*; *he hoped for justice—yet met bloodshed! / for righteousness—yet heard an outcry!*), `5:8, 11` (*bind house to house… push field up to field*; *wake early… twilight… ablaze*), `5:14` (**`Sheol`** *widens its gullet and gapes its jaws without limit; down plunge her splendor and her crowd*), `5:15–16` (*bows down / laid low*; *stands high… proves holy*), `5:18` (*cords of vanity, dragging sin as with a cart rope*), **`5:20`** (*pronounce evil good and good evil, who set darkness as light and light as darkness, who set bitter as sweet and sweet as bitter!*), `5:21, 23` (*discerning in their own estimation*; *clear the guilty… strip the righteous of their right*), `5:24–25` (*scorned*; *sweepings in the open streets… anger has not turned back, and his hand remains outstretched!*), `5:27–28, 30` (*drowses… sandal thong breaks*; *honed sharp… strung and bent*; *rumble… surging roar… turns black beneath its clouds*). |

---

## 4. Verdict

**PASS 2B COMPLETE (`65` surgical `OLV` edits, `0` errors, `0` warnings, all Hard Locks and Pass 2A fixes intact, `auditor_model == ""`). Ready for Pass 3.**
