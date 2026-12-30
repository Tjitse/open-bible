# Pass 2B Literary, Poetic Cadence & Clean-Room Audit — Psalms 17–20 (`B3`)

- **Scope:** `translations/ot/PSA/ch_17.json` through `ch_20.json` (`4` chapters, `91` MT verses: `3` prose superscriptions + `88` poetic verses)
- **Governance:** `CHARTER.md` v2.0, `exports/audit/OT_PSA_17_20_pass2a.md` (all `4` Pass 2A fidelity/apparatus fixes preserved untouched), cross-checked against parallel `translations/ot/2SA/ch_22.json`
- **`auditor_model`:** Preserved untouched (`""`) across all `4` chapters (reserved for Pass 3)
- **Total Verse-Level Edits Applied:** `53` replacements across `53` verses (`ch_17`: `12`, `ch_18`: `23`, `ch_19`: `13`, `ch_20`: `5`) — **all `OAV` analytical lines and all `exegetical_note` Pass 2A fixes left untouched**

---

## 1. Hard Locks, Poetic Structure & Hygiene Verification

| Check | Expected | Verified | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `91` vv (`17:15`, `18:51`, `19:15`, `20:10`) | `4` ch / `91` vv | PASS |
| Prose / Poetry Line Parity | `3` prose (`18:1, 19:1, 20:1`, `0` `\n`); `88` poetic (`l_oav == l_olv == l_odv >= 2`) | `3` prose / `88` poetic (exact parity) | PASS |
| `Selah` Placement (`20:4`) | Dedicated short line (`\nSelah`) in all 3 tiers | `3/3` tiers end with `\nSelah` | PASS |
| `H3068` (`יְהוָה`) | `34` (`OAV: 34 YHWH`, `OLV/ODV: 34 Yahweh`, `0` `LORD`) | `34 / 34 / 34`, `0` `LORD` (incl. `3×` in `18:1`) | PASS |
| `H7585` (*Sheol*, `18:6`) | `1/1` across all 3 tiers | `Sheol` in `OAV`/`OLV`/`ODV` | PASS |
| Masoretic *Ketiv/Qere* | `3/3` (`17:11, 17:14, 18:51`) | `3/3` verified via `verify_wisdom` | PASS |
| Pass 2A Apparatus Fixes | `4/4` preserved (`18:2, 18:50, 18:51, 19:14`) | `4/4` verbatim intact | PASS |
| Curly Quotes & Hygiene | `0` ASCII quotes, `0` single `[...]` in `OLV`/`ODV`, `0` `*`/`_`, `0` doubled words, `0` `ODV` `shall`/contractions/archaisms | `0` violations (`18:2–51` multi-verse `“...”` balanced `1/1` per tier) | PASS |
| `auditor_model` | Empty string (`""`) in all `4` chapters | `""` across `ch_17–20` | PASS |

---

## 2. Parallel Continuity Check: `PSA 18` vs. `2SA 22`

Checked all `51` verses of `PSA 18` side-by-side against `translations/ot/2SA/ch_22.json`:
- **Harmonized verbatim-MT motifs & diction:** `18:5` (`closed around me`), `18:7` (`In my anguish ... out of his temple ... entered his ears`), `18:9` (`Smoke rose upward ... devouring fire poured ... glowing coals blazed out`), `18:10` (`He bent the heavens low and descended, with thick storm-gloom`), `18:21`/`18:25` (`in measure with my righteousness / by the cleanness of my hands`), `18:22` (`guarded the ways of Yahweh`), `18:26–27` (`Toward the ...`), `18:29` (`illuminates my darkness`), `18:31` (`the utterance of Yahweh is fire-refined; he stands as a shield for all who shelter in him`), `18:36` (`bestowed on me`), `18:40` (`assailants`), `18:43` (`I ground them fine`), `18:51` (`extending steadfast love to his anointed one`).
- **Preserved genuine MT divergences:** `18:1` (`grasp` vs. `hand` of Saul, plus Davidic/choirmaster heading), `18:2` (absent in `2 Sam 22`), `18:3` (tricolon vs. `2 Sam 22:2–3`), `18:5` (`cords` vs. `breakers`), `18:8` (`mountains` vs. `heavens`), `18:11` (`swooped` vs. `appeared`), `18:12` (`dark rain-waters` vs. `gathered mass`), `18:13–14` (`clouds broke forth` + `hailstones` refrain), `18:16` (`waters` + 2nd-person address), `18:23` (`cast aside from me` vs. `turn aside from them`), `18:24` (`with him` vs. `toward him`), `18:26` (`man` `גְּבַר` vs. `warrior` `גִּבּוֹר`), `18:28` (`For you ... haughty eyes` vs. `your eyes rest on the haughty`), `18:29` (`make my lamp shine` vs. `are my lamp`), `18:32` (`except` vs. `apart from`), `18:33` (`girds` vs. `stronghold`), `18:36` (3-colon expansion with `right hand`), `18:38` (`overtook` vs. `destroyed`), `18:39` (no `consumed`), `18:42` (`cried for help` vs. `looked around`), `18:43` (`dust before the wind` / `cast them out`), `18:44` (`people` / `appointed`), `18:45` (reversed colon order), `18:46` (`trembling` vs. `faltering`), `18:47` (single `Rock`), `18:48` (`subdues` vs. `brings down`), `18:49` (`man of violence`, `delivers`), `18:51` (`magnifies deliverance` Qere vs. `tower of deliverance` Qere).

---

## 3. Itemized Clean-Room & Literary Edits (`53` Verse-Level Edits)

### Psalm 17 (`ch_17.json` — `12` Edits)
| Verse | Tier | Key Revision & Rationale (De-Echoing / Fidelity / Cadence) |
|---|---|---|
| `17:1` | `OLV` | Broke verbatim ESV echo (*Hear a just cause, O LORD; attend to my cry! Give ear to my prayer from lips free of deceit*) → `Hear a righteous plea, O Yahweh; / pay heed to my ringing cry; / open your ear to my prayer from lips without deceit.` |
| `17:2` | `OLV` | Broke ESV cadence (*From your presence let my vindication come*) → `Let my verdict go out from before you; / let your eyes gaze straight upon equity.` |
| `17:3` | `OLV` | Replaced ESV *visited me in the night* → `inspecting me by night` (keeps `crucible` and `found nothing amiss`). |
| `17:5` | `OLV`, `ODV` | Broke ESV/NIV echo (*steps have held fast to your paths; my feet have not slipped*) → `OLV`: `clung fast to your tracks; / my footsteps have never given way.`; `ODV`: `I have kept walking straight along your paths, / and my feet have not stumbled once.` |
| `17:6` | `OLV` | Broke verbatim ESV (*I call upon you, for you will answer me, O God; incline your ear to me; hear my words*) → `I call to you, for you answer me, O God; / turn your ear toward me and hear my utterance.` |
| `17:7` | `OLV` | Broke ESV structure (*Wondrously show your steadfast love, O Savior of those who seek refuge...*) → `Make marvelous your steadfast love, / O rescuer of those who shelter from attackers by your right hand.` |
| `17:8` | `OLV` | Differentiated colon 2 from ESV/NIV (*hide me in the shadow of your wings*) → `shelter me beneath the shadow of your wings`. |
| `17:11` | `OLV` | Broke ESV echo (*to cast us down to the ground*) → `they fix their gaze to hurl us to the earth.` |
| `17:12` | `OLV` | Broke ESV echo (*like a lion eager to tear... young lion lurking in...*) → `He resembles a lion hungry to rend its prey, / a young lion crouching in shadowed coverts.` |
| `17:13` | `OLV` | Broke ESV echo & `9w` `OLV`/`ODV` overlap → `Rise up, O Yahweh! Intercept him and force him down; / free my life from the wicked by your sword,` |
| `17:14` | `OLV` | Broke ESV echoes & `9w` `OLV`/`ODV` overlap → `from mortals by your hand, O Yahweh, / from people of the passing age whose share belongs to this life alone. / Their bellies you fill from your stored-up wealth; / they are sated with children and pass their surplus to their young.` |
| `17:15` | `OLV` | Broke ESV cadence (*when I awake, I shall be satisfied with your likeness*) → `As for me, in righteousness I will gaze upon your face; / upon awaking, your very likeness will satisfy me.` |

### Psalm 18 (`ch_18.json` — `23` Edits)
| Verse | Tier | Key Revision & Rationale |
|---|---|---|
| `18:1` | `ODV` | Reduced `19w` `OLV`/`ODV` overlap while preserving `כַּף` vs. `יַד` (`from the grip of all his enemies and from the hand of Saul`). |
| `18:5` | `OLV` | Broke ESV *cords of death encompassed me*, aligned with `2SA 22:5` → `closed around me`. |
| `18:7` | `OLV`, `ODV` | Broke verbatim ESV Ps 18:6 (*In my distress I called upon the LORD... reached his ears*), honored `לְפָנָיו תָּבוֹא`, aligned with `2SA 22:7` (`OLV`: `In my anguish... lifted my cry for help... came before him into his ears`; `ODV`: `entered his ears`). |
| `18:9` | `OLV` | Aligned cadence with `2SA 22:9` (`rose upward`, `poured`, `blazed out`). |
| `18:10` | `OLV` | Broke KJV/ESV *bowed the heavens and came down*, aligned with `2SA 22:10` → `He bent the heavens low and descended, / with thick storm-gloom beneath his feet.` |
| `18:18` | `OLV` | Broke ESV *too strong for me* → `for their strength surpassed mine.` |
| `18:20` | `ODV` | Reduced `7w` `OLV`/`ODV` overlap → `because he found delight in me`. |
| `18:21` | `OLV` | Broke ESV *according to the cleanness of my hands*, aligned with `2SA 22:21` → `in measure with my righteousness; / by the cleanness of my hands`. |
| `18:22` | `OLV` | Broke ESV *kept the ways of the LORD*, aligned with `2SA 22:22` → `guarded the ways of Yahweh, / and have not wickedly turned away`. |
| `18:23` | `OLV` | Broke ESV *did not put away from me*, honored Hiphil `אָסִיר` → `did not cast aside from me`. |
| `18:25` | `OLV` | Aligned inclusio with `18:21` & `2SA 22:25` while preserving MT `of my hands`. |
| `18:26` | `OLV` | Broke verbatim ESV (*With the merciful you show yourself merciful; with the blameless man...*), aligned with `2SA 22:26` while preserving MT `man` (`גְּבַר`). |
| `18:27` | `OLV` | Matched `18:26` and `2SA 22:27` cadence (`toward the pure you reveal yourself pure, / but toward the crooked you prove yourself shrewd`). |
| `18:29` | `OLV` | Broke ESV *For it is you who light my lamp*, aligned with `2SA 22:29` → `For you yourself make my lamp shine; / Yahweh my God illuminates my darkness.` |
| `18:31` | `OLV` | Broke ESV *shield for all who take refuge in him*, aligned verbatim MT with `2SA 22:31` (`the utterance of Yahweh is fire-refined; / he stands as a shield for all who shelter in him`). |
| `18:32` | `ODV` | Reduced `9w` `OLV`/`ODV` overlap → `Who truly is God besides Yahweh? / Who else is a solid rock except our God?` |
| `18:35` | `OLV` | Broke verbatim ESV Ps 18:34 (*trains my hands for war, so that my arms can bend a bow of bronze*) → `He drills my hands for warfare, / so my arms may bend a bow of bronze.` |
| `18:36` | `OLV` | Broke ESV echo & `8w` overlap, aligned with `2SA 22:36` → `You have bestowed on me the shield of your salvation; / your right hand sustains me, ...` |
| `18:38` | `OLV` | Broke ESV *I pursued my enemies and overtook them, and did not turn back*, aligned with `2SA 22:38` → `I pursued my foes and overtook them, / never turning back until they were consumed.` |
| `18:40` | `OLV` | Aligned `קָמַי` with `2SA 22:40` → `you forced my assailants to kneel beneath me.` |
| `18:43` | `OLV` | Broke ESV *beat them fine as dust*, aligned verb with `2SA 22:43` → `I ground them fine as dust before the wind; / like mire in the streets I cast them out.` |
| `18:50` | `OLV` | Differentiated colon 2 from ESV *sing to your name*, echoing `OAV` `make-melody` → `and make melody to your name.` |
| `18:51` | `OLV` | Broke ESV echo, highlighted MT Qere `מַגְדִּיל` vs. `2SA 22:51` tower → `He magnifies deliverance for his king, / extending steadfast love to his anointed one, / to David and to his offspring forever.”` |

### Psalm 19 (`ch_19.json` — `13` Edits — Primary Clean-Room Focus)
| Verse | Tier | Key Revision & Rationale |
|---|---|---|
| `19:2` | `OLV`, `ODV` | Eliminated verbatim KJV/ESV/NIV *The heavens declare the glory of God* in `ODV` and NIV echo in `OLV`; restored Hebrew chiasm in `OLV` (`The heavens recount the glory of God, / and the work of his hands the expanse proclaims.`); `ODV`: `The heavens tell of God’s glory, / and the vaulted sky shows what his hands have made.` |
| `19:3` | `OLV`, `ODV` | Eliminated verbatim NIV/ESV *Day after day pours forth speech; night after night reveals knowledge* → `OLV`: `Day to day lets utterance brim forth, / and night to night discloses knowledge.` (captures spring-gush `יַבִּיעַ`); `ODV`: `Each passing day sends forth a fresh stream of speech, / and each night shares new knowledge with the next.` |
| `19:4` | `OLV` | Broke ESV *There is no speech, nor are there words* → `No speech is uttered, and there are no words; / their voice goes unheard.` |
| `19:5` | `OLV`, `ODV` | Rebalanced `בָּהֶם` word order & broke `7w` overlap (`has pitched a tent for the sun`) → `OLV`: `Yet across all the earth their measuring line stretches, / and their words reach the farthest end of the world. / For the sun he has pitched a tent in the heavens,`; `ODV`: `High in the sky God has set up a tent for the sun,` |
| `19:6` | `OLV` | Broke ESV *comes out like a bridegroom* → `which steps forth like a bridegroom from his wedding canopy,` |
| `19:7` | `OLV` | Broke ESV *rising is from the end of the heavens... nothing is hidden from its heat* → `From one rim of the heavens it sets out, / and its circuit turns to their farthest edge; / nothing can lie hidden from its heat.` (preserves `hidden` hinge to v. 13). |
| `19:8` | `OLV` | Broke verbatim ESV *reviving the soul... making wise the simple* & `8w` overlap → `The instruction of Yahweh is whole, renewing the soul; / the testimony of Yahweh is faithful, lending wisdom to the simple.` |
| `19:9` | `OLV`, `ODV` | Broke verbatim ESV/KJV *rejoicing the heart* and NIV *giving light to the eyes* & `8w` overlap → `OLV`: `The precepts of Yahweh are upright, gladdening the heart; / the commandment of Yahweh is radiant, brightening the eyes.`; `ODV`: `pure and bright, giving clear light to the eyes.` |
| `19:10` | `OLV` | Broke verbatim NIV *The fear of the LORD is pure, enduring forever* → `The fear of Yahweh is undefiled, standing forever; / the judgments of Yahweh are truth, righteous as one.` |
| `19:11` | `OLV` | Differentiated from ESV/NIV & `ODV` *straight from the comb* → `Far more desirable than gold are they, even plentiful fine gold; / sweeter than honey, than flowing drops of the honeycomb.` |
| `19:12` | `OLV` | Broke verbatim ESV *Moreover, by them is your servant warned; in keeping them there is great reward* → `Indeed, by them your servant takes warning; / in guarding them lies abundant reward.` |
| `19:14` | `OLV` | Broke ESV echo & `8w` overlap while preserving `אֵיתָם` / `וְנִקֵּיתִי` → `Hold your servant back also from insolent sins; / do not let them gain mastery over me. / Then I will be blameless, cleared of great transgression.` |
| `19:15` | `OLV` | Differentiated cola 1–2 from ESV/NIV (*words of my mouth... meditation of my heart... acceptable/pleasing*) while preserving canonical `my Rock and my Redeemer` → `May the speech of my mouth win acceptance, / and the quiet meditation of my heart please you, / O Yahweh, my Rock and my Redeemer.` |

### Psalm 20 (`ch_20.json` — `5` Edits)
| Verse | Tier | Key Revision & Rationale |
|---|---|---|
| `20:4` | `OLV` | Broke ESV *remember all your offerings and regard with favor your burnt...* & `8w` overlap, sharpened `יְדַשְּׁנֶה` → `May he call to mind all your grain offerings, / and deem your burnt offering rich with favor. / Selah` |
| `20:5` | `OLV` | Broke ESV *grant you your heart’s desire and fulfill all your plans*, honored `עֲצָתְךָ` → `May he grant the desire of your heart, / and bring every counsel of yours to fulfillment.` |
| `20:6` | `OLV` | Broke ESV *shout for joy... banners... fulfill all your petitions* → `Let us raise a shout of joy at your victory, / and lift high our standards in the name of our God! / May Yahweh bring all your requests to pass.` |
| `20:7` | `OLV` | Broke verbatim ESV (*he will answer him from his holy heaven with the saving might of his right hand*) & `9w` overlap → `Now I know that Yahweh rescues his anointed one; / out of his sacred heavens he will answer him / with mighty deeds of salvation from his right hand.` |
| `20:9` | `OLV` | Broke verbatim ESV/NIV (*They collapse and fall... rise up and stand firm*) & `8w` overlap → `They buckle and fall, / while we rise, restored and upright.` |

---

## 4. Post-Edit Verification Output

- **`verify_wisdom.verify_range("PSA", range(17, 21))`:**
  `{'book': 'PSA', 'chapters': 4, 'verses': 91, 'issues': ['PSA 17: missing auditor_model', 'PSA 18: missing auditor_model', 'PSA 19: missing auditor_model', 'PSA 20: missing auditor_model'], 'warnings': [], 'info': [], 'h3068': 34, 'h3069': 0, 'h3050': 0, 'oav_yhwh': 34, 'olv_yahweh': 34, 'odv_yahweh': 34, 'poetry': 88, 'sheol_ok': 1, 'kq_ok': 3, 'kq_total': 3, 'kq_pairs': 3, 'auditor_ok': 0}`
- **`export_bible.audit_ot_chapter("PSA", ch, src, tr)`:**
  - `PSA 17`: `errs=[], warns=[]`
  - `PSA 18`: `errs=[], warns=[]`
  - `PSA 19`: `errs=[], warns=[]`
  - `PSA 20`: `errs=[], warns=[]`
- **Curly Quotes & Hygiene:** `0` ASCII quotes, `0` unbalanced quotes (`18:2–51`: `1/1` in all 3 tiers), `0` single `[...]` in `OLV`/`ODV`, `0` markdown `*`/`_`, `0` `LORD`, `0` doubled words, `0` `ODV` `shall`/contractions/archaisms, `20:4` `\nSelah` dedicated line in all 3 tiers, `18:6` `Sheol` in all 3 tiers, all `4/4` Pass 2A edits verified intact.
- **Status:** **PASS — `0` errors, `0` warnings** (`4` expected `missing auditor_model` notices). Ready for Pass 3 Blind Back-Translation & final `"auditor_model"` sign-off.
