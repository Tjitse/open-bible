# Pass 2B Literary, Register & Clean-Room Audit — 2 Samuel 1–3 (`2SA`)

- **Scope:** `translations/ot/2SA/ch_01.json` – `ch_03.json` (`98` verses: `27 + 32 + 39`)
- **Governance:** `CHARTER.md` v2.0 (Pass 2B — Literary, Register & Clean-Room; `auditor_model` left `""` for Pass 3)
- **Automated Gate (`export_bible.audit_ot_chapter`):**
  - `ch_01`: `([], [])` — **0 errors, 0 warnings**
  - `ch_02`: `([], [])` — **0 errors, 0 warnings**
  - `ch_03`: `([], [])` — **0 errors, 0 warnings**

---

## 1. Itemized Surgical Edits

### Chapter 1 (`ch_01.json` — 14 edit hunks across 13 verses)
| Ref | Tier | Change & Rationale |
|---|---|---|
| `1:1` | `OLV` | `Now it came about after the death of Saul... that David stayed two days in Ziklag.` → `After the death of Saul, when David had returned from defeating the Amalekites, David remained two days in Ziklag.` (Removes NASB *Now it came about* cadence while preserving the `Josh 1:1`/`Judg 1:1` opening echo.) |
| `1:2` | `OLV` | `behold, a man arrived from Saul’s camp, with his clothes torn... When he came to David` → `there came a man from Saul’s camp, with his garments torn... When he reached David` (Removes KJV *behold* cliché; improves dignified literary flow.) |
| `1:4` | `OLV` | `How did the matter go? ... moreover, many of the people` → `How did things turn out? ... many of the people` (Breaks ESV *How did the matter go?* echo and smooths *moreover* stiffness.) |
| `1:4` | `ODV` | `Tell me right away!` → `Please tell me.` (Aligns with `הַגֶּד־נָא לִי` without over-adding *right away*.) |
| `1:12` | `ODV` | `for the whole house of Israel` → `for the house of Israel` (Trims unattested *whole*.) |
| `1:14` | `OLV` | `How was it that you were not afraid to stretch out your hand to destroy the anointed one of Yahweh?` → `How were you not afraid to stretch out your hand to destroy Yahweh’s anointed one?` (Breaks ESV *How is it you were not afraid* phrasing; tighter force.) |
| `1:18` | `OLV` | `; behold, it is written in the Book of Jashar:` → `—indeed, it is written in the Book of Jashar:` (Removes verbatim KJV/ESV *behold, it is written* echo.) |
| `1:19` | `OLV` | `Your splendor, O Israel` → `The splendor, O Israel` (Matches definite-article MT `הַצְּבִי` rather than ESV *Your glory, O Israel*.) |
| `1:20` | `OLV` | `nor daughters of the uncircumcised exult in triumph.` → `nor the daughters of the uncircumcised exult.` (Trims redundant *in triumph* and balances syllable cadence.) |
| `1:21` | `OLV` | `O hills of Gilboa, may neither dew nor rain fall on you, nor fields yielding sacred offerings,` → `O mountains of Gilboa, let neither dew nor rain fall on you, nor fields yield sacred offerings,` (Restores exact `הָרֵי` *mountains* and parallel verbs *fall ... yield*; preserves Pass 2A fix `left unanointed with oil`.) |
| `1:21` | `ODV` | `the shields of mighty warriors were cast aside` → `the shield of mighty warriors was cast aside` (Matches singular MT `מָגֵן` and sharpens parallel with `even Saul’s own shield`; preserves `not anointed with oil`.) |
| `1:22` | `OLV` | `never drew back,` → `never recoiled,` (Eliminates archery ambiguity — *drew back a bow* suggests aiming to fire rather than retreating from `לֹא נָשׂוֹג אָחוֹר`.) |
| `1:23` | `OLV` | `swifter than eagles were they,\nmightier than lions.` → `they were swifter than eagles,\nand mightier than lions.` (Removes archaic inverted syntax while avoiding bare KJV doublet.) |
| `1:24` | `OLV` | `scarlet and fine delights,` → `scarlet and luxuries,` (Tightens concrete noun rendering of `עֲדָנִים`.) |
| `1:26` | `OLV` | `how dear and precious you were to me!` → `how deeply dear you were to me!` (Replaces doubled adjective with faithful rendering of `נָעַמְתָּ ... מְאֹד`.) |
| `1:27` | `ODV` | `are lost forever!”` → `are lost!”` (Trims unattested *forever*.) |

### Chapter 2 (`ch_02.json` — 2 edit hunks)
| Ref | Tier | Change & Rationale |
|---|---|---|
| `2:26` | `OLV` | `Must the sword devour forever? Do you not know that it will end in bitterness? How long will it be before you order...` → `Will the sword devour forever? Do you not know that the end will be bitter? How long before you order...` (Tightens rhetorical punch and avoids ESV *Must the sword* echo.) |
| `2:31` | `OLV` | `had struck down of Benjamin and of Abner’s men three hundred and sixty men who died.` → `had struck down three hundred and sixty men from Benjamin and from Abner’s forces, and all of them died.` (Smooths clunky Hebrew-ese and breaks KJV-like word order.) |

### Chapter 3 (`ch_03.json` — 5 edit hunks)
| Ref | Tier | Change & Rationale |
|---|---|---|
| `3:12` | `OLV` | `and behold, my hand will be with you` → `and see—my hand will be with you` (Removes remaining KJV *behold* in OLV; keeps `2ms` override on `עִמָּךְ`.) |
| `3:24` | `OLV` | `so that he is now clean gone?` → `so that he is now completely gone?` (Breaks ESV *clean gone* phrasing.) |
| `3:33` | `ODV` | `like a reckless fool?` → `like a senseless fool?` (Fixes semantic drift — `נָבָל` denotes an ignoble/senseless fool, not careless recklessness; preserves 2 lines exact.) |
| `3:38` | `OLV` | `a prince and a great man has fallen this day in Israel?` → `a commander and a great man has fallen today in Israel?` (Breaks near-verbatim KJV/ESV wording and aligns with `שַׂר` *commander*.) |
| `3:39` | `OLV` | `May Yahweh repay the evildoer according to his wickedness.` → `May Yahweh repay the evildoer according to his evil.` (Preserves cognate `הָרָעָה כְּרָעָתוֹ` echo.) |

---

## 2. Hard Locks & Hygiene Verification

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter` (`ch_01..03`) | `([], [])` on all 3 chapters (`0` errors, `0` warnings) |
| `H3068` (`YHWH` / `Yahweh` / `Yahweh`) | `ch_01`: `3/3/3`, `ch_02`: `4/4/4`, `ch_03`: `4/4/4` (`11/11/11` total; `0` all-caps `LORD`) |
| `3:29` `H6879` | `skin disease` in OAV, OLV, ODV; `0` `leprosy`/`leper`/`lepers`/`leprous` |
| `K/Q` (`9/9`: `1:8, 11, 16; 2:23; 3:2, 3, 12, 15, 25`) | Qere in primary tiers; both `Ketiv` and `Qere` cited in `exegetical_note` |
| `3:12` `2ms` override (`עִמָּךְ`) | Preserved |
| `2SA 1:19–27` poetry lock | `is_poetry: true`, exact `[2, 4, 3, 3, 4, 3, 2, 3, 2] = 26` lines in OAV/OLV/ODV; `1:21` preserves `left unanointed with oil` (no `no more`) |
| `2SA 3:33–34` poetry lock | `is_poetry: true`, exact `[2, 4] = 6` lines in OAV/OLV/ODV; `3:34` has zero `behind you` |
| Prose verses (`87` vv) | `is_poetry: false`, `0` `\n` |
| `ODV` register | `0` `shall`, `0` contractions, `0` single `[...]` brackets, `0` `behold` |
| `OLV` register | `0` contractions, `0` single `[...]` brackets, `0` `behold` (down from `3×`), `0` KJV archaisms |
| Typography & quote nesting | `0` ASCII quotes, `0` stray `*`/`_`, `0` doubled words; chapter double/single quote nesting depth = `0` across all 3 tiers in all 3 chapters |
| Public note hygiene | `0` internal filenames (`brief_*.md`, `CHARTER.md`, `*.xml`), `0` raw JSON/XML keys (`has_lxx_text`, `x-suspended`, `JSON`, `offset`) |
| `auditor_model` | `""` on all 3 chapters (left unstamped for Pass 3) |
