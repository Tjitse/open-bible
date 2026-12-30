# Pass 2B Literary / Clean-Room Audit — Isaiah (`ISA`) Chapters 50–55 (`B11`)

> **Governance:** Audited under `CHARTER.md` v2.0, `data/ot/ISA/brief_ISA.md`, and `data/ot/glossary_major_prophets.json`. Clean-room literary review targeting verbatim/near-verbatim echoes of commercial English translations (KJV/ESV/NIV/NASB/BSB/CSB), archaicisms, register drift, and poetic cadence across all `91` verses (`1,284` WLC/OSHB tokens), with maximum care on **Third Servant Song (`50:4–9`)**, **Fourth / Suffering Servant Song (`52:13–53:12`)**, and **Invitation (`55:1–13`)**.
>
> **Status:** Complete — **`35` surgical literary/clean-room edits** applied across all `6` chapters (`ch_50.json`–`ch_55.json`). **All `15` Pass 2A fixes preserved verbatim.** `auditor_model: ""` intentionally preserved across all `6` chapters for Pass 3.

---

## 1. Quantitative Ground-Truth & Hard-Lock Verification

| Chapter | Verses | Tokens | `H3068` | `H3069` | `H3050` | `H7585` | Divine Names (`OAV`/`OLV`/`ODV`) | K/Q (`v/p`) | `is_poetry` | `auditor_model` |
|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|---|
| `50` | `11` | `176` | `3` | `4` (`50:4, 5, 7, 9`) | `0` | `0` | `7/7/7` (`YHWH`/`Yahweh`) | `0/0` | `11/11` | `""` |
| `51` | `23` | `334` | `11` | `0` | `0` | `0` | `11/11/11` | `0/0` | `23/23` | `""` |
| `52` | `15` | `202` | `8` | `1` (`52:4`) | `0` | `0` | `9/9/9` | `2/3` (`52:2; 52:5×2`) | `15/15` | `""` |
| `53` | `12` | `166` | `4` | `0` | `0` | `0` | `4/4/4` | `0/0` | `12/12` | `""` |
| `54` | `17` | `221` | `8` | `0` | `0` | `0` | `8/8/8` | `1/1` (`54:16`) | `17/17` | `""` |
| `55` | `13` | `185` | `5` | `0` | `0` | `0` | `5/5/5` | `1/1` (`55:13`) | `13/13` | `""` |
| **Total** | **`91`** | **`1,284`** | **`39`** | **`5`** | **`0`** | **`0`** | **`44/44/44`** | **`4/5`** | **`91/91`** | **All `""`** |

- **Lineation & Parity:** `91/91` poetic verses (`>= 2` lines each), exact `\n` line parity across `OAV`/`OLV`/`ODV`.
- **Hygiene & Register:** `0` ASCII quotes, `100%` balanced curly quotes (multi-verse speech spans: `50:1–3`, `51:22–23`, `52:4–6`), `0` all-caps `LORD`, `0` `behold`/`shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`/`->`, `0` internal meta-language. All word ratios inside `[0.85, 4.20]`.
- **Archaicisms Removed in `OLV`/`ODV`:** `unto` (`53:12`), `Hark!` (`52:8`), `smitten` (`53:4`), `exceedingly` (`52:13`), `travail` (`53:11`), `but one` (`51:2`), `even I` (`51:12`), `midst` (`52:11` `OLV` & `ODV`).
- **`53:11` MT Lock:** Primary tiers (`OAV`, `OLV`, `ODV`) preserve MT `יִרְאֶה יִשְׂבָּע` strictly **without inserting *light*** (apparatus documents `1QIsaᵃ`, `1QIsaᵇ`, and Swete LXX `δεῖξαι αὐτῷ φῶς`).
- **`53:9` NT Back-Import Removed:** Removed `found` (not in MT `וְלֹא מִרְמָה בְּפִיו`, imported in some English versions from `1 Pet 2:22` `εὑρέθη`).

---

## 2. Pass 2A Preservation Verification (`15/15` Verbatim Intact)

All `15` Pass 2A edits were programmatically verified intact after Pass 2B edits:

| # | Ref | Field | Verified Substring / Fix | Status |
|---:|---|---|---|---|
| 1 | `50:6` | `exegetical_note` | `H1460a` | Verified |
| 2 | `50:11` | `exegetical_note` | `H2131a` | Verified |
| 3 | `51:6` | `exegetical_note` | `מָלַח I` / `H4414a` | Verified |
| 4 | `51:23` | `exegetical_note` | `H1460a` | Verified |
| 5 | `52:11` | `exegetical_note` | Exact Swete clause order (`ἀπόστητε ἀπόστητε, ἐξέλθατε ἐκεῖθεν καὶ ἀκαθάρτου μὴ ἅψησθε, ἐξέλθατε ἐκ μέσου αὐτῆς, ἀφορίσθητε`) | Verified |
| 6 | `52:14` | `exegetical_note` | `H4893a, attested only here in BDB; OSHB shares base H4893 with ritual-corruption מָשְׁחָת H4893b in Lev 22:25` | Verified |
| 7 | `52:15` | `exegetical_note` | `nineteen OT Hiphil occurrences` | Verified |
| 8 | `53:3` | `exegetical_note` | `מִמֶּנּוּ is morphologically ambiguous between 3ms` | Verified |
| 9 | `53:8` | `exegetical_note` | `למות` | Verified |
| 10 | `53:12` | `literary` | `on behalf of the transgressors.` | Verified |
| 11 | `53:12` | `exegetical_note` | `חָלַק I H2505a` | Verified |
| 12 | `54:12` | `exegetical_note` | `שֶׁמֶשׁ H8121, BDB sub-sense ‘pinnacle/battlement’` | Verified |
| 13 | `54:15` | `exegetical_note` | `גּוּר II (‘stir up strife / attack’, H1481b` | Verified |
| 14 | `55:3` | `exegetical_note` | `nearly verbatim in Acts 13:34 (Δώσω ὑμῖν τὰ ὅσια Δαυὶδ τὰ πιστά)` | Verified |
| 15 | `55:5` | `exegetical_note` | `with pausal 2ms suffix` | Verified |

---

## 3. Complete Itemized Edit Log (`35` Surgical Edits)

| # | File | Ref | Tier | Before | After | Rationale |
|---:|---|---|---|---|---|---|
| 1 | `ch_50.json` | `50:1` | `literary` | `Or which of my creditors is it to whom I sold you?` | `Or to which of my creditors did I sell you?` | De-echoes ESV (`Or which of my creditors is it to whom I have sold you?`); tighter syntax. |
| 2 | `ch_50.json` | `50:3` | `literary` | `I clothe the heavens with gloom, / and make sackcloth their covering.”` | `I clothe the heavens in gloom, / and set sackcloth as their covering.”` | De-echoes ESV; mirrors Hebrew `אָשִׂים` (`set`). |
| 3 | `ch_50.json` | `50:4` | `literary` | `the tongue of those who are taught, / that I may know how to sustain the weary with a word. / Morning by morning he awakens— / he awakens my ear to listen as those who are taught.` | `the tongue of trained disciples, / so that I know how to uphold the weary with a word. / Morning by morning he rouses— / he rouses my ear to listen like trained disciples.` | Breaks 4-line ESV echo while keeping plural `לִמּוּדִים` symmetry and elliptical `יָעִיר`. |
| 4 | `ch_50.json` | `50:4` | `dynamic` | `opening my ear to listen eagerly like a devoted learner.` | `rousing my ear to listen eagerly like a devoted learner.` | Distinguishes `יָעִיר` (`rouse`) from `50:5` `פָּתַח` (`opened`). |
| 5 | `ch_50.json` | `50:5` | `literary` | `I did not turn backward.` | `nor did I draw backward.` | De-echoes ESV/NASB (`turned not backward` / `did not turn back`). |
| 6 | `ch_50.json` | `50:6` | `literary` | `I did not hide my face from insults and spitting.` | `I did not shield my face from insults and spitting.` | De-echoes ESV/NIV (`hide/hid my face`). |
| 7 | `ch_50.json` | `50:7` | `literary` | `therefore I have not been disgraced. / Therefore I have set my face like flint, / and I know that I will not be put to shame!` | `for that reason I have not been humiliated. / For that reason I have fixed my face like flint, / and I know that I will not stand in shame!` | Breaks heavy 3-line ESV echo while keeping doubled `עַל־כֵּן` and flint imagery. |
| 8 | `ch_50.json` | `50:8` | `literary` | `The one who vindicates me is near! / Who will contend with me? Let us stand together! / Who is my adversary at law? Let him step forward to face me!` | `Near at hand is the one who vindicates me! / Who will press a charge against me? Let us take our stand together! / Who is my adversary at law? Let him step forward to meet me!` | De-echoes ESV; heightens judicial cadence and preserves `מַצְדִּיקִי`. |
| 9 | `ch_50.json` | `50:9` | `literary` | `See, all of them will wear out like a garment; / the moth will devour them!` | `See, every one of them will wear thin like a garment; / the moth will consume them!` | De-echoes ESV (`all of them will wear out like a garment`). |
| 10 | `ch_51.json` | `51:1` | `literary` | `Listen to me, you who pursue righteousness, / you who seek Yahweh: / look to the rock from which you were hewn, / and to the quarry of the pit from which you were dug!` | `Listen to me, you who press after righteousness, / you who search for Yahweh: / look to the rock from which you were carved, / and to the hollow of the pit from which you were dug!` | Breaks 4-line ESV echo; `hollow of the pit` exact for `מַקֶּבֶת בּוֹר`. |
| 11 | `ch_51.json` | `51:2` | `literary` | `for when he was but one I called him, / and I blessed him and made him many!` | `for he was a single man when I called him, / yet I blessed him and multiplied his number!` | Removes archaic/ESV `but one` and CSB/NIV `made him many`. |
| 12 | `ch_51.json` | `51:4` | `literary` | `Give attention to me, my people, / and give ear to me, my nation! / For instruction will go forth from me, / and I will establish my justice as a light for the peoples.` | `Turn your attention to me, my people, / and lend your ear to me, my nation! / For instruction will go out from me, / and I will set my justice firmly as a light for the peoples.` | Breaks ESV echo across lines 1–4. |
| 13 | `ch_51.json` | `51:5` | `literary` | `the coastlands wait for me, / and for my arm they wait in hope.` | `the coastlands look for me, / and for my arm they wait in hope.` | Differentiates Hebrew verbs `יְקַוּוּ` and `יְיַחֵלוּן`. |
| 14 | `ch_51.json` | `51:9` | `literary` | `Awake, awake, put on strength, O arm of Yahweh! / Awake as in days of old, in generations long ago! / Was it not you who cut Rahab in pieces, / who pierced the dragon?` | `Awake, awake! Clothe yourself in strength, arm of Yahweh! / Rise as in the days of old, the generations of ages past! / Was it not you who split Rahab apart, / who pierced the sea monster?` | Breaks 4-line ESV echo; aligns `sea monster` (`תַּנִּין`) with glossary lock (`Gen 1:21`). |
| 15 | `ch_51.json` | `51:12` | `literary` | `I, even I, am he who comforts you! / Who are you to be afraid of a mortal who dies, / of a son of man who is made like grass,` | `I—yes, I—am the one who comforts you! / Who are you to fear a mortal who dies, / a son of man who is given over like grass,` | Breaks KJV/ESV `I, even I, am he`; `given over` exact for `יִנָּתֵן`. |
| 16 | `ch_52.json` | `52:1` | `literary` | `Awake, awake! Put on your strength, O Zion! / Put on your garments of splendor, O Jerusalem, the holy city!` | `Awake, awake! Dress yourself in strength, O Zion! / Array yourself in robes of splendor, O Jerusalem, the holy city!` | De-echoes ESV (`Put on your strength... Put on your beautiful garments`). |
| 17 | `ch_52.json` | `52:8` | `literary` | `Hark! Your watchmen lift up their voice; / together they raise a shout of joy! / For eye to eye they see / the return of Yahweh to Zion!` | `The cry of your watchmen! They raise their voice; / together they shout for joy! / For eye to eye they witness / the return of Yahweh to Zion!` | Removes archaicism `Hark!`; matches nominal `קוֹל צֹפַיִךְ`; breaks ESV echo. |
| 18 | `ch_52.json` | `52:11` | `literary` | `Depart, depart, go out from there! / Touch nothing that is unclean! / Go out from the midst of her, purify yourselves,` | `Depart, depart, come out from there! / Touch nothing unclean! / Leave from within her, make yourselves pure,` | Removes `midst`; breaks ESV echo (`Depart, depart, go out from there... midst... purify yourselves`). |
| 19 | `ch_52.json` | `52:11` | `dynamic` | `Step out from her midst and keep yourselves pure,` | `Leave her behind and keep yourselves pure,` | Removes `midst` from `ODV`. |
| 20 | `ch_52.json` | `52:13` | `literary` | `he will be high and lifted up, and exalted exceedingly!` | `he will rise high, be lifted up, and stand greatly exalted!` | Removes stiff `exceedingly`; breaks ESV echo while keeping triple ascending crescendo. |
| 21 | `ch_52.json` | `52:14` | `literary` | `Just as many were appalled at you— / so marred was his appearance beyond any human likeness, / and his form beyond the sons of humankind—` | `Just as many stood appalled at you— / so disfigured was his appearance beyond any man, / and his form beyond the sons of humankind—` | De-echoes ESV (`marred... human semblance...`); stark, exact `מִשְׁחַת`. |
| 22 | `ch_52.json` | `52:15` | `literary` | `kings will shut their mouths because of him,` | `at him kings will shut their mouths,` | Breaks ESV echo (`kings shall shut their mouths because of him`); mirrors fronted `עָלָיו`. |
| 23 | `ch_53.json` | `53:4` | `literary` | `smitten by God, and brought low in affliction.` | `struck by God, and bowed down in affliction.` | Removes archaic/KJV/ESV `smitten`. |
| 24 | `ch_53.json` | `53:5` | `literary` | `the chastisement that brings our peace lay upon him,` | `the chastening that brings our peace lay upon him,` | De-echoes KJV/ESV `chastisement`. |
| 25 | `ch_53.json` | `53:9` | `literary` | `nor was any deceit found in his mouth.` | `nor was any deceit in his mouth.` | Removes NT `1 Pet 2:22` (`εὑρέθη`) `found` import absent from MT; breaks KJV/ESV/NIV. |
| 26 | `ch_53.json` | `53:10` | `literary` | `he will gaze upon his offspring and prolong his days, / and the good purpose of Yahweh will prosper in his hand.` | `he will gaze upon his offspring and lengthen his days, / and the purpose of Yahweh will succeed by his hand.` | De-echoes ESV (`prolong his days` / `prosper in his hand`); removes unattested `good`. |
| 27 | `ch_53.json` | `53:11` | `literary` | `After the bitter travail of his soul he will look and be fully satisfied;` | `After the deep anguish of his soul he will look and be fully satisfied;` | Removes archaic/KJV `travail`; NO *light* inserted in primary tiers. |
| 28 | `ch_53.json` | `53:12` | `literary` | `because he poured out his life unto death` | `because he poured out his life to death` | Removes archaicism `unto`; preserves Pass 2A `on behalf of the transgressors.` verbatim. |
| 29 | `ch_54.json` | `54:1` | `literary` | `For more are the children of the desolate woman / than the children of her who is married, says Yahweh.` | `For far more are the children of the desolate woman / than the children of the wedded wife, says Yahweh.` | De-echoes ESV (`the children of her who is married`). |
| 30 | `ch_54.json` | `54:2` | `literary` | `Enlarge the site of your tent,` | `Make wider the space of your tent,` | De-echoes ESV (`Enlarge the place of your tent`). |
| 31 | `ch_54.json` | `54:3` | `literary` | `For you will spread abroad to the right and to the left,` | `For you will expand outward to the right and to the left,` | De-echoes ESV (`spread abroad to the right and to the left`). |
| 32 | `ch_54.json` | `54:4` | `literary` | `and remember the reproach of your widowhood no more!` | `and the reproach of your widowhood you will recall no longer!` | De-echoes ESV/KJV (`remember no more`); mirrors fronted Hebrew word order. |
| 33 | `ch_54.json` | `54:10` | `literary` | `Though the mountains may depart and the hills be shaken, / my steadfast love will not depart from you, / and my covenant of peace will never be shaken,` | `Though the mountains may move and the hills be shaken, / my steadfast love will never move from you, / and my covenant of peace will never be shaken,` | De-echoes ESV (`depart... depart`); retains exact verb pairings (`יָמוּשׁ`/`תָּמוּט`). |
| 34 | `ch_54.json` | `54:17` | `literary` | `No weapon formed against you will succeed, / and every tongue that rises against you in judgment you will refute! / This is the heritage of the servants of Yahweh, / and their vindication comes from me, declares Yahweh.` | `No weapon crafted against you will prevail, / and every tongue that stands against you in court you will refute! / Such is the inheritance of Yahweh’s servants, / and their vindication is from me, declares Yahweh.` | Breaks heavy 4-line ESV echo while keeping full forensic force and exact Hebrew terms. |
| 35 | `ch_55.json` | `55:3` | `literary` | `Incline your ear and come to me; / listen, so that your soul may live! / And I will make with you an everlasting covenant: / the sure, steadfast mercies promised to David!` | `Bend your ear and come to me; / listen, so that your soul may live! / I will seal an everlasting covenant with you: / the faithful, enduring mercies pledged to David!` | Breaks ESV echo (`Incline your ear... make with you an everlasting covenant... sure`). |

---

## 4. Final Automated Gate Verification

- **`export_bible.audit_ot_chapter("ISA", ch, src, tr)`:**
  - `ch 50: ([], [])`
  - `ch 51: ([], [])`
  - `ch 52: ([], [])`
  - `ch 53: ([], [])`
  - `ch 54: ([], [])`
  - `ch 55: ([], [])`
- **`verify_major_prophets.py ISA` (filtered `ISA 50–55`):** `0` warnings and `0` non-auditor errors — only the `6` expected `missing auditor_model` notices (`auditor_model: ""` preserved across all `6` chapters for Pass 3).
- **Hygiene Scanner:** `0` ASCII quotes, `0` stray markdown/`->`, `0` `[...]`/`behold`/`shall`/contractions/`unto`/`Hark!`/`smitten`/`travail`/`exceedingly`/`midst` in `OLV`/`ODV`, `0` *light* in `53:11` primary tiers, `15/15` Pass 2A fixes verified verbatim.
