# Pass 2B — Literary, Clean-Room & Register Audit: Deuteronomy 12–15 (`DEU 12–15`)

- **Scope:** `translations/ot/DEU/ch_12.json` – `ch_15.json` (**4 chapters, 102 verses**, 1,553 WLC tokens)
- **Primary Base Text:** Masoretic Text (Westminster Leningrad Codex via `openscriptures/morphhb`, CC BY 4.0)
- **Governance & Locks Checked:** `CHARTER.md` v2.0 §5, `data/ot/glossary_pentateuch.json` (146 locked entries — untouched), `data/ot/DEU/brief_12_26.md`, `exports/audit/OT_DEU_12_15_fidelity_audit.md` (all 7 Pass 2A fixes preserved!), `translations/ot/LEV/ch_11.json` (all animal locks preserved!)
- **`auditor_model` Status:** Left strictly `""` on all 4 chapters (to be stamped only at Pass 3)
- **Surgical Edits Applied:** **90** tier edits across **81** verses (**`OLV`: 81**, **`ODV`: 9**, **`OAV`: 0**, **`exegetical_note`: 0**)
  - `DEU 12`: **32** tier edits (`30 OLV` + `2 ODV`) across 30 verses (untouched: `12:3`)
  - `DEU 13`: **18** tier edits (`17 OLV` + `1 ODV`) across 17 verses (untouched: `13:16, 17`)
  - `DEU 14`: **12** tier edits (`12 OLV` + `0 ODV`) across 12 verses (`14:2, 6, 7, 8, 9, 10, 22, 23, 24, 26, 28, 29`; all animal locks `14:4–5, 11–20` & `14:21` preserved untouched)
  - `DEU 15`: **28** tier edits (`22 OLV` + `6 ODV`) across 22 verses (untouched: `15:16`)
- **Final Machine Audit:** `export_bible.audit_ot_chapter('DEU', ch, src, tr)` → **`0 errors, 0 warnings`** on all 4 chapters (`12, 13, 14, 15`)

---

## 1. Per-Chapter Quantitative & Governance Verification Matrix

| Chapter | Verses | Tier Edits (`OLV` / `ODV`) | `H3068` (`YHWH` / `Yahweh` / `Yahweh`) | `LORD` | Foreign `gods` (`OAV` / `OLV` / `ODV`*) | Poetry / `\n` | `, saying:` / `, saying,` (`OLV`/`ODV`) | `ODV` `shall` / Contractions | Brackets `[...]` (`OLV`/`ODV`) | Straight Quotes / Balanced `“ ”` | `auditor_model` | `export_bible` Result |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`DEU 12`** | 31 | **32** (`30` / `2`) | **26** (`26` / `26` / `26`) | 0 | **6** (`6` / `6` / `6`) | 0 / 0 | 0 | 0 / 0 | 0 | 0 / 100% | `""` | `0 errors, 0 warnings` |
| **`DEU 13`** | 19 | **18** (`17` / `1`) | **11** (`11` / `11` / `11`) | 0 | **4** (`4` / `6` / `7`) | 0 / 0 | 0 | 0 / 0 | 0 | 0 / 100% | `""` | `0 errors, 0 warnings` |
| **`DEU 14`** | 29 | **12** (`12` / `0`) | **11** (`11` / `11` / `11`) | 0 | **0** (`0` / `0` / `0`) | 0 / 0 | 0 | 0 / 0 | 0 | 0 / 100% | `""` | `0 errors, 0 warnings` |
| **`DEU 15`** | 23 | **28** (`22` / `6`) | **15** (`15` / `15` / `15`) | 0 | **0** (`0` / `0` / `0`) | 0 / 0 | 0 | 0 / 0 | 0 | 0 / 100% | `""` | `0 errors, 0 warnings` |
| **TOTAL** | **102** | **90** (`81` / `9`) | **63** (`63` / `63` / `63`) | **0** | **10** (`10` / `12` / `13`) | **0 / 0** | **0** | **0 / 0** | **0** | **0 / 100%** | **`""`** | **`0 errors, 0 warnings`** |

\*All `10` underlying foreign `H430` occurrences (`12:2, 3, 30 [2×], 31 [2×]; 13:3, 7, 8, 14`) are strictly lowercase `gods` across all 3 tiers (`0` capitalized `Gods`). Parenthetical appositions in `OLV` (`13:7, 14`) and `ODV` (`13:3, 7, 14`) account for the extra lowercase `gods` echoes carried forward from Pass 1/2A.

### Short-Verse Word-Count Ratios (`0.85–4.20` Gate)
- `DEU 12:4` (5 tok): OAV `11w (2.20)`, OLV `9w (1.80)`, ODV `12w (2.40)` — **PASS**
- `DEU 14:3` (4 tok): OAV `9w (2.25)`, OLV `6w (1.50)`, ODV `7w (1.75)` — **PASS**
- `DEU 14:11` (4 tok): OAV `7w (1.75)`, OLV `6w (1.50)`, ODV `6w (1.50)` — **PASS**
- `DEU 14:13` (5 tok): OAV `14w (2.80)`, OLV `11w (2.20)`, ODV `9w (1.80)` — **PASS**
- `DEU 14:14` (4 tok): OAV `7w (1.75)`, OLV `6w (1.50)`, ODV `4w (1.00)` — **PASS**
- `DEU 14:16` (5 tok): OAV `15w (3.00)`, OLV `9w (1.80)`, ODV `9w (1.80)` — **PASS**
- `DEU 14:17` (5 tok): OAV `14w (2.80)`, OLV `8w (1.60)`, ODV `8w (1.60)` — **PASS**
- `DEU 14:18` (5 tok): OAV `16w (3.20)`, OLV `13w (2.60)`, ODV `11w (2.20)` — **PASS**
- `DEU 14:20` (4 tok): OAV `9w (2.25)`, OLV `7w (1.75)`, ODV `7w (1.75)` — **PASS**
- `DEU 15:1` (5 tok): OAV `13w (2.60)`, OLV `12w (2.40)`, ODV `14w (2.80)` — **PASS**

*(Zero ratio warnings across all 102 verses; zero doubled adjacent words; zero stray markdown `*`/`_` in `exegetical_note`.)*

---

## 2. Hard Locks & Pass 2A Fixes Verification

| Lock / Pass 2A Fix | Status |
| :--- | :---: |
| **`H3068` (`63×` exact, `0` `LORD`)** | **PASS** |
| **`10×` lowercase `gods` (`12:2, 3, 30 [2×], 31 [2×]; 13:3, 7, 8, 14`)** | **PASS** |
| **`12:5` centralization & `לְשִׁכְנוֹ` (`his dwelling`)** | **PASS** |
| **`12:15, 22, 15:22` `gazelle`** | **PASS** |
| **`13:1` `from it` (`מִמֶּנּוּ`)** | **PASS** |
| **`13:16` K/Q `that city` (`Qere` `הַהִיא`)** | **PASS** |
| **`14:2` `treasured possession` (`סְגֻלָּה`)** | **PASS** |
| **`14:4–20` harmonized w/ `LEV 11` (`14:16` `OAV` `barn-owl [water-hen]`)** | **PASS** |
| **`14:21` `young goat in its mother’s milk`** | **PASS** |
| **`15:1` `שְׁמִטָּה` (`release` / `cancellation of debts`)** | **PASS** |
| **`15:4` vs `15:11` ideal/reality tension** | **PASS** |
| **Pass 2A Edit #1 (`12:5` `OAV` comma handoff `there,`)** | **PASS** |
| **Pass 2A Edit #2 (`12:17` note `one verb (εὔξησθε) and one pronoun (ὑμῶν) to 2mp.`)** | **PASS** |
| **Pass 2A Edit #3 (`12:31` note `Swete LXX omits Κυρίῳ on the first occurrence`)** | **PASS** |
| **Pass 2A Edit #4 (`13:4` note `shifts the first ‘your God’ and ‘your heart’ from 2mp to 2ms σου`)** | **PASS** |
| **Pass 2A Edit #5 (`13:6` note `using ἐξάρατε from the parallel LXX verses`)** | **PASS** |
| **Pass 2A Edit #6 (`14:16` `OAV` `barn-owl [water-hen];`)** | **PASS** |
| **Pass 2A Edit #7 (`15:22` note `with disjunctive ἢ (‘as a gazelle or a deer’)`)** | **PASS** |
| **`auditor_model: ""` preserved on all 4 files** | **PASS** |

---

## 3. Summary of Key Literary, Clean-Room & Register Improvements

1. **Speech-intro harmonization:** Verified `0` residual `, saying:` or `, saying,` markers in `OLV`/`ODV` across all 102 verses; tightened `15:9` and `15:11` `OLV` with clean colon introductions before direct speech, and cleaned `12:30` `OLV` nested quote punctuation (`“How did these nations serve their gods, that I too may do likewise?”`).
2. **Elimination of verbatim ESV/NIV/NRSV multi-clause echoes:** Pass 2B uncovered extensive near-verbatim commercial echoes in Draft/Pass-2A `OLV` (including `12:8, 13, 16, 19, 23, 24, 28`; `13:2, 4, 5, 9, 11, 19`; `14:2, 6, 7, 9`; `15:1, 2, 3, 5, 6, 8, 10, 13, 14, 15, 19, 20, 21, 23`) and subtle NIV echoes in `ODV` (`12:1`; `13:9`; `15:10, 11, 14, 15, 18`). All were re-voiced independently directly from WLC Hebrew without diluting lexical precision or covenant cadence.
3. **Internal Deuteronomic harmonization:**
   - **Inclusio `12:4` ↔ `12:31` (`OLV`):** `You shall not do so to Yahweh your God.` ↔ `You shall not do so to Yahweh your God, for every abomination...` (matching WLC `לֹא־תַעֲשׂוּן/תַעֲשֶׂה כֵן לַיהוָה`).
   - **`בְּשַׁעֲרֶיךָ` (`OLV`):** Harmonized `within your gates` consistently across `12:12, 15, 17, 18, 21; 14:21, 27, 28, 29; 15:7, 22` (replacing borrowed `within your towns`).
   - **`מִשְׁלַח יָדֶךָ` (`OLV`):** Harmonized `every undertaking of your hand` across `12:7, 18; 15:10`.
   - **Blood disposal (`OLV`):** Harmonized `consume ... pour it out upon the ground like water` across `12:16, 24; 15:23`.
   - **`בְּעֵינֵי יְהוָה` (`OLV`):** Restored concrete metaphor `in the eyes of Yahweh` at `12:25, 28; 13:19` (echoing `12:8` `in his own eyes`).
   - **`דָּבַק` (`OLV`):** Linked `cling to him` (`13:5`) with `cling to your hand` (`13:18`).
   - **`אֶבְיוֹן` (`OLV`):** Linked `needy person` (`15:4`) and `needy` (`15:7, 9, 11`).
   - **Cross-verse continuity:** Fixed `14:25–26` `OLV` verb parallelism (`go ...; there spend ... and eat ... and rejoice`) and tightened `15:13–14` `OLV` semicolon handoff.

---

## 4. Itemized Edit Log (90 Tier Edits Across 81 Verses)

### 4.1 Deuteronomy 12 (`ch_12.json` — 32 edits: 30 `OLV`, 2 `ODV`)
| Ref | Tier | Rationale | New Reading |
| :--- | :---: | :--- | :--- |
| `12:1` | `OLV` | Break ESV/NRSV echo | `These are the statutes and ordinances you shall take care to observe in the land Yahweh, the God of your fathers, has given you to possess, throughout all the days you live on the earth.` |
| `12:1` | `ODV` | Break NIV `careful to follow` echo | `These are the statutes and decrees you must faithfully obey in the land Yahweh, the God of your ancestors, has given you to possess, for as long as you live on the earth.` |
| `12:2` | `OLV` | Break ESV echo; crisp cadence | `You shall utterly destroy every place where the nations you are dispossessing served their gods—on the high mountains, on the hills, and beneath every leafy tree.` |
| `12:4` | `OLV` | Break ESV echo; literal `12:4↔12:31` inclusio | `You shall not do so to Yahweh your God.` |
| `12:5` | `OLV` | Break ESV echo; keep `לְשִׁכְנוֹ` & comma | `Rather, seek the place Yahweh your God will choose from all your tribes to set his name there as his dwelling; to that place you shall come,` |
| `12:6` | `OLV` | Break ESV echo; smooth `12:5→6` handoff | `bringing there your burnt offerings and sacrifices, your tithes and the contribution of your hand, your vow offerings and freewill offerings, along with the firstborn of your herds and flocks.` |
| `12:7` | `OLV` | Break ESV echo; harmonize `undertaking` | `There you shall eat before Yahweh your God, rejoicing—you and your households—in every undertaking of your hand with which Yahweh your God has blessed you.` |
| `12:8` | `OLV` | Eliminate verbatim ESV echo | `You shall not follow all the ways we practice here today, each man doing what is right in his own eyes,` |
| `12:8` | `ODV` | Clean rhythm & anti-echo | `You must not keep on doing things as we do here today, with each one doing whatever seems right in his own eyes,` |
| `12:9` | `OLV` | Break ESV `not as yet` echo | `because until now you have not entered the resting place and the inheritance Yahweh your God is giving you.` |
| `12:10` | `OLV` | Break ESV echo; keep `dwell` & `securely` | `Once you cross over the Jordan and dwell in the land Yahweh your God is granting you as an inheritance, and he gives you rest from every enemy on all sides so that you dwell securely,` |
| `12:11` | `OLV` | Break ESV echo; preserve Name Theology | `then there—at the place Yahweh your God will choose to make his name dwell—you shall bring all I command you: your burnt offerings and sacrifices, your tithes and the contribution of your hand, and all the choicest of your vow offerings pledged to Yahweh.` |
| `12:12` | `OLV` | Tighten cadence; keep `gates` | `And you shall rejoice before Yahweh your God—you and your sons and daughters, your male and female servants, and the Levite who is within your gates, because he has no portion or inheritance with you.` |
| `12:13` | `OLV` | Eliminate verbatim ESV echo | `Take heed not to offer your burnt offerings in just any place you see,` |
| `12:14` | `OLV` | Break ESV echo | `only at the place Yahweh will choose within one of your tribes—there you shall present your burnt offerings, and there you shall carry out all that I command you.` |
| `12:15` | `OLV` | Break ESV echo; harmonize `gates`; keep `gazelle` | `Yet whenever your appetite desires, you may slaughter and eat meat within all your gates, in keeping with the blessing Yahweh your God has given you. Unclean and clean alike may eat it, as one eats gazelle and deer.` |
| `12:16` | `OLV` | Eliminate verbatim ESV echo; harmonize blood refrain | `Only the blood you shall not consume; pour it out upon the ground like water.` |
| `12:17` | `OLV` | Break ESV echo; harmonize `gates` | `Within your gates you may not eat the tithe of your grain, new wine, or fresh oil; nor the firstborn of your herd and flock; nor any vow offering you pledge, nor your freewill offerings, nor the contribution of your hand;` |
| `12:18` | `OLV` | Break ESV echo; harmonize `undertaking` | `but before Yahweh your God you shall eat them, at the place Yahweh your God will choose—you, your son and daughter, your male and female servants, and the Levite who is within your gates—rejoicing before Yahweh your God in every undertaking of your hand.` |
| `12:19` | `OLV` | Eliminate verbatim ESV echo | `Guard yourself against neglecting the Levite all the days you live upon your land.` |
| `12:20` | `OLV` | Break ESV echo; keep `appetite` (`נֶפֶשׁ`) | `When Yahweh your God widens your borders, just as he spoke to you, and you say, “Let me eat meat,” because your appetite craves meat, you may eat meat as much as your appetite desires.` |
| `12:21` | `OLV` | Break ESV echo; harmonize `gates` | `Should the place Yahweh your God will choose to set his name there lie too far from you, you may slaughter from the herd and flock Yahweh has given you, just as I commanded you, and eat within your gates to the full desire of your appetite.` |
| `12:22` | `OLV` | Break ESV echo; keep `gazelle` & `together` | `As gazelle and deer are eaten, so you shall eat it; the unclean and the clean may dine on it together.` |
| `12:23` | `OLV` | Eliminate verbatim ESV echo | `Hold firm only against eating the blood, for the blood is the life; you shall not eat the life together with the flesh.` |
| `12:24` | `OLV` | Eliminate verbatim ESV echo; harmonize `12:16` | `Do not consume it; pour it out upon the ground like water.` |
| `12:25` | `OLV` | Break ESV echo; restore `eyes of Yahweh` | `Refrain from eating it, so that all may fare well for you and your children after you, as you do what is right in the eyes of Yahweh.` |
| `12:26` | `OLV` | Break ESV echo; smooth `12:26→27` | `Yet the holy offerings that belong to you and your vow offerings you shall take with you and bring to the place Yahweh will choose,` |
| `12:27` | `OLV` | Break ESV echo; keep `upon the altar` | `presenting your burnt offerings—both flesh and blood—upon the altar of Yahweh your God. As for your other sacrifices, their blood shall be poured out upon the altar of Yahweh your God, while you may eat the flesh.` |
| `12:28` | `OLV` | Eliminate near-verbatim ESV echo; harmonize `12:25` | `Take heed and obey all these words I command you, so that things may fare well for you and your children after you forever, as you do what is good and right in the eyes of Yahweh your God.` |
| `12:29` | `OLV` | Break ESV echo | `When Yahweh your God cuts off from before you the nations you are entering to dispossess, and you dispossess them and settle in their land,` |
| `12:30` | `OLV` | Break ESV echo; clean nested quote | `guard yourself lest you be snared into following them once they are destroyed before you; and do not inquire after their gods, asking, “How did these nations serve their gods, that I too may do likewise?”` |
| `12:31` | `OLV` | Break ESV echo; exact `12:4↔12:31` inclusio | `You shall not do so to Yahweh your God, for every abomination Yahweh hates they have performed for their gods; they even burn their sons and daughters in the fire to their gods.` |

### 4.2 Deuteronomy 13 (`ch_13.json` — 18 edits: 17 `OLV`, 1 `ODV`)
| Ref | Tier | Rationale | New Reading |
| :--- | :---: | :--- | :--- |
| `13:1` | `OLV` | Break ESV echo; keep `from it` lock | `Every word I command you, take care to observe; do not add to it, and do not take away from it.` |
| `13:2` | `OLV` | Eliminate verbatim ESV echo | `Should a prophet or a dreamer of dreams arise in your midst and present you with a sign or a wonder,` |
| `13:3` | `OLV` | Break ESV echo | `and that sign or wonder he spoke of comes to pass, and he says, “Let us go after other gods”—whom you have not known—“and let us serve them,”` |
| `13:4` | `OLV` | Eliminate verbatim ESV echo | `you shall not heed the words of that prophet or that dreamer of dreams; Yahweh your God is testing you, to learn whether you love Yahweh your God with all your heart and all your soul.` |
| `13:5` | `OLV` | Eliminate verbatim ESV echo; `cling`→`13:18` | `Follow after Yahweh your God and revere him; keep his commandments and listen to his voice; serve him and cling to him.` |
| `13:6` | `OLV` | Break ESV echo; faithful `thrust` (`נָדַח`) | `And that prophet or dreamer of dreams shall be put to death, for he spoke rebellion against Yahweh your God—who led you out of the land of Egypt and redeemed you from the house of slavery—trying to thrust you from the path Yahweh your God commanded you to walk. Thus you shall purge the evil from your midst.` |
| `13:7` | `OLV` | Break ESV echo; smooth apposition | `Should your brother, your mother’s own son, or your son or daughter, or the wife of your embrace, or your friend who is like your own soul entice you in secret, urging, “Let us go and serve other gods”—gods neither you nor your fathers have known,` |
| `13:8` | `OLV` | Break ESV echo | `among the gods of the surrounding peoples, near you or distant from you, from one end of the earth to the other—` |
| `13:9` | `OLV` | Eliminate verbatim ESV echo | `do not consent to him or listen to him; let your eye show him no pity, and do not spare or conceal him.` |
| `13:9` | `ODV` | Eliminate NIV echo | `do not consent to him or listen to him. Show no pity; neither spare him nor cover for him.` |
| `13:10` | `OLV` | Break ESV echo; emphatic `surely` | `Instead, you shall surely put him to death. Your own hand shall strike against him first to execute him, and then the hand of all the people.` |
| `13:11` | `OLV` | Eliminate verbatim ESV echo | `You shall stone him with stones so that he dies, for he tried to drive you away from Yahweh your God, who led you out of the land of Egypt, from the house of slavery.` |
| `13:12` | `OLV` | Break ESV/NRSV echo; faithful `in your midst` | `Then all Israel shall hear and fear, and never again commit an evil deed like this in your midst.` |
| `13:13` | `OLV` | Break NRSV echo; crisp opening | `If word reaches you about one of the cities Yahweh your God is giving you to inhabit,` |
| `13:14` | `OLV` | Break ESV echo | `that worthless men have gone out from your midst and led the inhabitants of their city astray, urging, “Let us go and serve other gods”—gods you have not known—` |
| `13:15` | `OLV` | Break ESV echo; match `established` (`נָכוֹן`) | `then you shall inquire, search out, and question thoroughly. If indeed it proves true and established that this abomination has been committed in your midst,` |
| `13:18` | `OLV` | Break ESV echo; link `cling` (`13:5`) & `burning` | `Nothing devoted to destruction shall cling to your hand, so that Yahweh may turn back from his burning anger, grant you mercy, show you compassion, and multiply you as he swore to your fathers,` |
| `13:19` | `OLV` | Eliminate near-verbatim ESV echo; `eyes of Yahweh` | `when you listen to the voice of Yahweh your God, observing all his commandments that I give you today, and doing what is right in the eyes of Yahweh your God.` |

### 4.3 Deuteronomy 14 (`ch_14.json` — 12 edits: 12 `OLV`, 0 `ODV`)
| Ref | Tier | Rationale | New Reading |
| :--- | :---: | :--- | :--- |
| `14:2` | `OLV` | Eliminate near-verbatim ESV echo; keep `treasured possession` | `For you are a people holy to Yahweh your God; from among all peoples on the face of the earth, Yahweh has chosen you to be his own treasured possession.` |
| `14:6` | `OLV` | Eliminate near-verbatim ESV echo; `divide` consistency | `Any animal that divides the hoof, having a hoof split cleanly in two, and chews the cud—that animal you may eat.` |
| `14:7` | `OLV` | Eliminate near-verbatim ESV echo; keep `LEV 11` order | `However, among those that chew the cud or have a cloven hoof, you shall not eat the camel, the hare, or the rock hyrax; though they chew the cud, they do not divide the hoof, so they are unclean to you.` |
| `14:8` | `OLV` | Harmonize `divide` with `14:6–7`; crisp rhythm | `And the pig, because it divides the hoof yet does not chew the cud, is unclean to you. You shall not eat of their flesh, nor touch their carcasses.` |
| `14:9` | `OLV` | Eliminate verbatim ESV echo | `Among all that live in the waters, you may eat these: anything with fins and scales.` |
| `14:10` | `OLV` | Break ESV echo | `But anything lacking fins and scales you shall not eat; it is unclean to you.` |
| `14:22` | `OLV` | Break ESV echo | `You shall faithfully tithe all the produce of your seed that the field yields year by year.` |
| `14:23` | `OLV` | Break ESV echo; match `revere` (`13:5`) | `Before Yahweh your God, at the place he will choose to make his name dwell, you shall eat the tithe of your grain, new wine, and fresh oil, along with the firstlings of your herd and flock, so that you may learn to revere Yahweh your God always.` |
| `14:24` | `OLV` | Tighten syntax & break ESV echo | `If the distance is too great for you to carry the tithe, because the place Yahweh your God will choose to set his name is too far away when Yahweh your God blesses you,` |
| `14:26` | `OLV` | Break ESV echo; fix `14:25→26` parallelism (`spend`) | `there spend the silver on whatever your appetite desires—oxen or sheep, wine or strong drink, or anything your heart asks of you—and eat before Yahweh your God and rejoice, you and your household.` |
| `14:28` | `OLV` | Break ESV echo | `At the close of every three years, bring out the entire tithe of that year’s yield and store it within your gates.` |
| `14:29` | `OLV` | Break ESV echo; faithful `be satisfied` (`וְשָׂבֵעוּ`) | `Then the Levite—having no portion or inheritance with you—along with the resident alien, the fatherless, and the widow within your gates shall come, eat, and be satisfied, so that Yahweh your God may bless you in every work your hands undertake.` |

### 4.4 Deuteronomy 15 (`ch_15.json` — 28 edits: 22 `OLV`, 6 `ODV`)
| Ref | Tier | Rationale | New Reading |
| :--- | :---: | :--- | :--- |
| `15:1` | `OLV` | Eliminate verbatim ESV echo; keep `release` | `At the close of every seven years, you shall enact a release.` |
| `15:2` | `OLV` | Eliminate near-verbatim ESV echo; literal `release to Yahweh` | `This is how the release operates: every creditor shall cancel the loan he made to his neighbor; he shall not press his neighbor or his brother for repayment, because a release to Yahweh has been proclaimed.` |
| `15:3` | `OLV` | Eliminate verbatim ESV echo | `From a foreigner you may demand payment, yet whatever your brother owes you, your hand shall release.` |
| `15:4` | `OLV` | Break ESV echo; align `needy person` w/ `אֶבְיוֹן` & `Acts 4:34` | `Yet there shall be no needy person among you, for Yahweh will surely bless you in the land Yahweh your God is giving you to possess as an inheritance,` |
| `15:5` | `OLV` | Eliminate near-verbatim ESV echo | `provided you earnestly heed the voice of Yahweh your God, taking care to perform all this commandment I give you today.` |
| `15:6` | `OLV` | Eliminate verbatim ESV echo | `Because Yahweh your God will bless you just as he spoke to you, you shall lend to many nations without borrowing yourself, and rule over many nations without their ruling over you.` |
| `15:7` | `OLV` | Break ESV echo; harmonize `gates` & `needy` | `If a needy person is found among you—one of your brothers within any of your gates in the land Yahweh your God is giving you—do not harden your heart or close your hand toward your needy brother;` |
| `15:8` | `OLV` | Eliminate near-verbatim ESV echo | `rather, open your hand wide to him and generously lend enough to cover whatever he lacks.` |
| `15:9` | `OLV` | Clean colon speech intro; break ESV echo | `Guard yourself lest a worthless thought arise in your heart: “The seventh year, the year of release, is drawing near,” and your eye turn grudging toward your needy brother so that you give him nothing. Then he will cry out against you to Yahweh, and sin will be charged to you.` |
| `15:10` | `OLV` | Eliminate near-verbatim ESV echo; `grieve` (`2 Cor 9:7`) | `Give to him freely, without letting your heart grieve as you give; on this account Yahweh your God will bless you in all your labor and every undertaking of your hand.` |
| `15:10` | `ODV` | Break NIV echo | `Give to him gladly, without resentment when you give, for because of this Yahweh your God will bless you in all your labor and every project you take on.` |
| `15:11` | `OLV` | Break ESV echo; colon speech intro; link `15:4` | `The needy will never vanish from the land; therefore I command you: “Open your hand wide to your brother—to the poor and the needy in your land.”` |
| `15:11` | `ODV` | Break NIV echo; link `15:4` | `The needy will never completely disappear from the land; that is why I command you: “Keep your hand open wide to your fellow Israelites—the poor and needy in your land.”` |
| `15:12` | `OLV` | Break ESV echo; keep `Hebrew man or woman` | `Should your brother, whether a Hebrew man or woman, be sold to you and serve you six years, in the seventh year you shall send him out free.` |
| `15:13` | `OLV` | Eliminate verbatim ESV echo; `;` handoff to `15:14` | `When you send him out free, you shall not send him away empty-handed;` |
| `15:14` | `OLV` | Eliminate verbatim ESV echo; `15:13→14` continuity | `equip him lavishly from your flock, your threshing floor, and your winepress, giving to him in measure with how Yahweh your God has blessed you.` |
| `15:14` | `ODV` | Break NIV echo | `Send them off well supplied from your flock, your threshing floor, and your winepress, giving in proportion to the blessing Yahweh your God has bestowed on you.` |
| `15:15` | `OLV` | Eliminate verbatim ESV echo | `Remember that you were once a slave in the land of Egypt, and Yahweh your God redeemed you; that is why I give you this command today.` |
| `15:15` | `ODV` | Break NIV echo; keep `land of Egypt` & `redeemed` | `Never forget that you were once slaves in the land of Egypt and that Yahweh your God redeemed you. That is why I place this duty on you today.` |
| `15:17` | `OLV` | Break ESV echo; keep `servant` distinction | `then take an awl and drive it through his ear into the door, and he shall remain your servant for life. Do the same for your female servant.` |
| `15:17` | `ODV` | Remove unattested `lobe` (`בְּאָזְנוֹ` = `ear`) | `then take an awl and push it through his ear into the door, and he will become your servant for life. You must do the same for your female servant.` |
| `15:18` | `OLV` | Break ESV echo; keep `double the wages` | `Let it not seem burdensome to you to send him out free, for his six years of service have been worth double the wages of a hired worker; and Yahweh your God will bless you in everything you do.` |
| `15:18` | `ODV` | Break NIV echo | `Do not begrudge setting them free, for during six years they have delivered double the value of a hired worker. Yahweh your God will bless you in whatever you undertake.` |
| `15:19` | `OLV` | Eliminate verbatim ESV echo; faithful `oxen` (`שׁוֹרְךָ`) | `Every firstborn male born to your herd and flock you shall set apart as holy to Yahweh your God. Do not work the firstborn of your oxen, and do not shear the firstborn of your flock.` |
| `15:20` | `OLV` | Eliminate verbatim ESV echo | `Each year you and your household shall eat it in the presence of Yahweh your God, at the place Yahweh will choose.` |
| `15:21` | `OLV` | Eliminate verbatim ESV echo | `If it carries any blemish—lame or blind, or marred by any serious defect—you shall not sacrifice it to Yahweh your God.` |
| `15:22` | `OLV` | Break ESV echo; keep `gates` & `gazelle` | `Eat it within your gates; unclean and clean alike may eat it, as one eats gazelle and deer.` |
| `15:23` | `OLV` | Eliminate verbatim ESV echo; harmonize `12:16, 24` | `Only its blood you shall not consume; pour it out upon the ground like water.` |

---

## 5. Final Clean-Room & Scope Sign-Off
- **Untouched files:** `data/nt/`, `translations/nt/`, `GEN/`, `EXO/`, `LEV/`, `NUM/`, `DEU/ch_01..11.json`, `DEU/ch_16..34.json`, `data/ot/glossary_pentateuch.json`.
- **Modified files:** `translations/ot/DEU/ch_12.json`, `ch_13.json`, `ch_14.json`, `ch_15.json` (`auditor_model: ""` preserved on all 4).
- **Report written:** `exports/audit/OT_DEU_12_15_literary_audit.md`.
- **Pass 2B Verdict:** **PASS — READY FOR PASS 3 (Blind Back-Translation Audit & Final Stamp).**
