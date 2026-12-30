# Pass 2B Literary, Register & Clean-Room Audit — 2 Samuel 4–7 (`2SA`)

- **Scope:** `translations/ot/2SA/ch_04.json` – `ch_07.json` (`89` verses: `12 + 25 + 23 + 29`)
- **Governance:** `CHARTER.md` v2.0 (Pass 2B — Literary, Register & Clean-Room; `auditor_model` left `""` for Pass 3)
- **Automated Gate (`export_bible.audit_ot_chapter`):**
  - `ch_04`: `([], [])` — **0 errors, 0 warnings**
  - `ch_05`: `([], [])` — **0 errors, 0 warnings**
  - `ch_06`: `([], [])` — **0 errors, 0 warnings**
  - `ch_07`: `([], [])` — **0 errors, 0 warnings**

---

## 1. Itemized Surgical Edits (`30` edit hunks / `34` tier field updates across `28` verses)

### Chapter 4 (`ch_04.json` — 3 edits, 4 field changes)
| Ref | Tier | Change & Rationale |
|---|---|---|
| `4:4` | `OLV` | `and as she hurried in her flight, he fell and became lame.` → `and as she rushed to flee, he fell and became lame.` (Smooths cadence, stays closer to `וַיְהִי בְּחָפְזָהּ לָנוּס`, breaks ESV/NIV *hurried in her flight* echo.) |
| `4:6` | `ODV` | `and slipped away undetected.` → `and slipped away.` (Trims unattested interpretive adverb *undetected*; MT `נִמְלָטוּ` simply says *escaped/slipped away*.) |
| `4:11` | `OLV` | `an innocent, righteous man in his own house upon his bed! Now therefore, shall I not require his blood at your hand` → `a righteous man in his own house upon his bed! Now then, shall I not demand his blood from your hand` (Removes unattested doublet for single locked `צַדִּיק` `H6662`, sharpens contrast with *wicked men*, breaks KJV/ESV *Now therefore, shall I not require his blood at your hand*.) |
| `4:11` | `ODV` | `an innocent, righteous man on his own bed in his own home!` → `a righteous man on his own bed in his own home!` (Removes unattested doublet for single locked `צַדִּיק` `H6662`.) |

### Chapter 5 (`ch_05.json` — 10 edits, 11 field changes)
| Ref | Tier | Change & Rationale |
|---|---|---|
| `5:1` | `OLV` | `and said, “Behold, we are your bone and your flesh.` → `and said, “Here we are—we are your bone and your flesh.` (**Mandatory register fix:** eliminates sole remaining `behold` in `OLV` across chs. 4–7; accurately renders `הִנְנ֫וּ`.) |
| `5:2` | `OLV` | `In times past, even while Saul was king over us,` → `In earlier days, even while Saul was king over us,` (Breaks ESV *In times past, when Saul was king over us* cadence; keeps K/Q *Qere* and military idiom intact.) |
| `5:3` | `OLV` | `So all the elders of Israel came to the king at Hebron ... anointed David king over Israel.` → `So all the elders of Israel gathered to the king at Hebron ... anointed David as king over Israel.` (Freshens verbatim ESV cadence while preserving locked `made a covenant` and both `at Hebron` mentions.) |
| `5:3` | `ODV` | `anointed David king over all Israel.` → `anointed David king over Israel.` (Removes unattested LXX-only `all` to match MT `עַל־יִשְׂרָאֵל`.) |
| `5:6` | `OLV` | `who spoke to David, saying, “You shall not come in here; even the blind and the lame will ward you off!”—thinking, “David cannot enter here.”` → `who told David, “You shall not enter here; even the blind and the lame will turn you away!”—thinking, “David will not come in here.”` (Breaks ESV *ward you off* echo and restores literal future negation `לֹא־יָבוֹא`.) |
| `5:7` | `OLV` | `Nevertheless, David captured the stronghold of Zion—that is, the City of David.` → `Yet David captured the stronghold of Zion—the City of David.` (Tightens rhythm and breaks ESV *Nevertheless ... that is* echo.) |
| `5:8` | `OLV` | `let him get up through the water shaft` → `let him climb up by the water shaft` (Breaks ESV *get up the water shaft*; preserves *Qere* passive `שְׂנֻאֵי`.) |
| `5:12` | `OLV` | `And David knew that Yahweh had established him as king over Israel, and that he had exalted his kingdom` → `David understood that Yahweh had established him as king over Israel and lifted up his kingdom` (Breaks near-verbatim ESV cadence; captures `נִשֵּׂא` literally.) |
| `5:13` | `OLV` | `And David took more concubines and wives from Jerusalem after he came from Hebron, and more sons and daughters were born to David.` → `David took additional concubines and wives from Jerusalem after arriving from Hebron, and further sons and daughters were born to him.` (Breaks near-verbatim ESV cadence while preserving MT `concubines and wives` order.) |
| `5:17` | `ODV` | `anointed king over all Israel,` → `anointed king over Israel,` (Removes unattested `all` to match MT `עַל־יִשְׂרָאֵל`, consistent with `5:3`.) |
| `5:20` | `OLV` | `like a bursting flood of water!” Therefore that place was named Baal-perazim.` → `like water bursting through!” Therefore he named that place Baal-perazim.` (Sharpens `פֶּרֶץ` root echo and restores MT active verb `קָרָא`.) |

### Chapter 6 (`ch_06.json` — 9 edits, 9 field changes)
| Ref | Tier | Change & Rationale |
|---|---|---|
| `6:2` | `OLV` | `And David arose and went with all the people who were with him from Baale-judah to bring up from there the ark of God, which is called by the Name` → `David set out with all the people who accompanied him from Baale-judah to bring up from there the ark of God—called by the Name` (Breaks near-verbatim ESV opening; elevates processional cadence.) |
| `6:8` | `OLV` | `broken out with an outburst against Uzzah, and that place is called Perez-uzzah to this day.` → `burst forth with an outburst against Uzzah, and he named that place Perez-uzzah, as it remains to this day.` (Breaks ESV *broken out*, tightens `פָּרַץ`/`פֶּרֶץ` echo, and restores MT active `וַיִּקְרָא`.) |
| `6:11` | `ODV` | `and Yahweh richly blessed Obed-edom` → `and Yahweh blessed Obed-edom` (Trims unattested intensifier *richly*.) |
| `6:12` | `OLV` | `So David went and brought up the ark of God from the house of Obed-edom to the City of David with rejoicing.` → `So David went and brought the ark of God up from the house of Obed-edom into the City of David amid rejoicing.` (Breaks verbatim ESV sentence cadence.) |
| `6:14` | `OLV` | `And David danced with all his might before Yahweh, and David was girded with a linen ephod.` → `David whirled with all his might before Yahweh, girded with a linen ephod.` (Vividly renders rare Pilpel `מְכַרְכֵּר` matching `6:16` *leaping and whirling*; breaks ESV *danced with all his might*.) |
| `6:19` | `OLV` | `And he distributed to all the people, to the whole multitude of Israel, both men and women, to each person one cake of bread, one portion of meat, and one cake of raisins. Then all the people departed, each to his own house.` → `He distributed to all the people—to the entire multitude of Israel, men and women alike—one round loaf of bread, one portion of meat, and one pressed cake of raisins for each person. Then all the people returned, each to his own house.` (Breaks near-verbatim ESV cadence; accurately renders `חַלַּת לֶחֶם` and `אֲשִׁישָׁה`.) |
| `6:20` | `OLV` | `“How distinguished the king of Israel made himself today, uncovering himself today before the eyes of his servants’ maidservants, as one of the vulgar fellows shamelessly uncovers himself!”` → `“How honored the king of Israel made himself today—uncovering himself today in full sight of his servants’ maidservants, like some base fellow brazenly exposing himself!”` (Eliminates verbatim ESV clause *as one of the vulgar fellows shamelessly uncovers himself!* and restores `כָּבַד` ironic link to `6:22` *honored*.) |
| `6:21` | `OLV` | `David said to Michal, ... —and I will celebrate before Yahweh!` → `David answered Michal, ... —so I will celebrate before Yahweh!` (Sharpens dialogue transition and weqatal consequential force `וְשִׂחַקְתִּי`.) |
| `6:22` | `OLV` | `I will make myself even more undignified than this, and I will be humbled in my own eyes; yet by those very maidservants of whom you spoke, by them I shall be held in honor!”` → `I will make myself even lower than this, and appear lowly in my own eyes; yet among those very maidservants you named, among them I shall be honored!”` (Breaks ESV *of whom you have spoken, by them I shall be held in honor*; preserves `עִמָּם` parallelism, `כָּבַד` echo with `6:20`, and MT *in my own eyes*.) |

### Chapter 7 (`ch_07.json` — 8 edits, 10 field changes)
| Ref | Tier | Change & Rationale |
|---|---|---|
| `7:2` | `OLV` | `“Look, please: here I dwell in a house of cedar,` → `“See now: here I dwell in a house of cedar,` (Replaces stilted *Look, please:* with dignified literary *See now:* for `רְאֵה נָא`; zero `behold`.) |
| `7:5` | `OLV` | `‘Thus says Yahweh:` → `‘Thus declares Yahweh:` (Breaks KJV/ESV *Thus says the LORD* prophetic formula; maintains oracle dignity.) |
| `7:8` | `OLV` | `Now therefore, thus shall you speak to my servant David: ‘Thus says Yahweh of Hosts: I took you from the pasture, from following the sheep,` → `Now therefore, say to my servant David: ‘Thus declares Yahweh of Hosts: I took you from the pasture, from following the flock,` (Harmonizes *Thus declares* with `7:5`, smooths stiffness, restores *flock* for `הַצֹּאן`.) |
| `7:9` | `OLV` | `I have been with you wherever you went, and I have cut off every enemy from before you; and I will make your name great, like the names of the great ones of the earth.` → `I have been with you wherever you walked, and I have cut off all your enemies from your path; now I will make for you a great name, like the name of the great ones on the earth.` (Breaks ESV phrasing while preserving exact `Gen 12:2` echo *a great name*.) |
| `7:10` | `OLV` | `and violent men shall afflict them no longer as they did at the beginning,` → `and unjust men shall afflict them no longer as at the beginning,` (Breaks ESV *violent men shall afflict them*; closer to Hebrew `בְנֵי־עַוְלָה`.) |
| `7:11` | `OLV` | `from the time I appointed judges` → `even from the day I appointed judges` (Restores `מִן־הַיּוֹם` *day*.) |
| `7:11` | `ODV` | `I will grant you lasting peace from all your enemies.` → `I will grant you peace from all your enemies.` (Trims unattested *lasting*; preserves locked `make a house—a lasting dynasty—for you`.) |
| `7:19` | `OLV` | `for a great while to come—and is this your charter for humanity, Lord Yahweh?` → `for ages yet to come—and is this a charter for humanity, Lord Yahweh?` (Breaks verbatim ESV *for a great while to come*; removes unattested possessive *your* before `תּוֹרַת הָאָדָם`; preserves 2× locked `Lord Yahweh` and `house`.) |
| `7:25` | `OLV` | `and carry out all that you have declared.` → `and carry out what you have declared.` (Trims unattested *all*; MT `וַעֲשֵׂה כַּאֲשֶׁר דִּבַּרְתָּ`.) |
| `7:25` | `ODV` | `and carry out everything you have declared.` → `and carry out what you have declared.` (Trims unattested *everything*.) |

---

## 2. Hard Locks & Hygiene Verification

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter` (`ch_04..07`) | `([], [])` on all 4 chapters (`0` errors, `0` warnings) |
| `H3068` (`YHWH` / `Yahweh` / `Yahweh`) | `ch_04`: `2`, `ch_05`: `10`, `ch_06`: `21`, `ch_07`: `12` (`45` total; `0` all-caps `LORD`) |
| `H3069` (`7×` in `2SA 7`: `7:18, 19 [2×], 20, 22, 28, 29`) | `7×` `Lord YHWH` (`OAV`), `7×` `Lord Yahweh` (`OLV`), `7×` `Sovereign Yahweh` (`ODV`) |
| `H1004` (`בַּיִת`, `15×` in `2SA 7`) | `15/15` literal `house` across `OAV`, `OLV`, `ODV` |
| Davidic Covenant locks (`7:11–16, 23`) | `make` (`7:11`), `offspring` (`7:12`), `kingdom` (`7:12, 13, 16`), `throne` (`7:13, 16`), `rod` (`7:14`), doubled `forever` (`7:16`), `for you` / `for yourself` (`7:23`) — all intact across all 3 tiers |
| `ch_05` K/Q (`3` vv / `5` pairs: `5:2 [3×], 5:8, 5:24`) | Primary tiers follow *Qere*; both `Ketiv` and `Qere` cited in `exegetical_note` |
| Prose structure (`89` vv) | All `is_poetry: false`, `0` `\n` |
| `ODV` register | `0` `shall`, `0` contractions, `0` single `[...]`, `0` `behold`, `0` archaisms |
| `OLV` register | `0` `behold` (down from `1×` at `5:1`), `0` contractions, `0` single `[...]`, `0` KJV archaisms |
| Typography & quote nesting | `0` ASCII quotes, `0` stray `*`/`_`, `0` doubled words; chapter double/single quote nesting depth = `0` across all 3 tiers in all 4 chapters |
| Public note & DSS hygiene | `0` internal filenames (`brief_*.md`, `CHARTER.md`, `*.xml`), `0` raw JSON/XML keys (`has_lxx_text`, `x-suspended`, `JSON`, `offset`, `note n=`), `0` `4Q52`/`4QSamᵇ`, `0` English doubled words |
| `auditor_model` | `""` on all 4 chapters (left unstamped for Pass 3) |
