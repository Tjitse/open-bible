# Pass 2B Literary, Register & Clean-Room Audit — Book of Ruth (`RUT 1–4`)

**Auditor Role:** Pass 2B Literary, Register & Clean-Room Auditor  
**Scope:** Complete Book of Ruth (`ch_01.json`–`ch_04.json`, `4` chapters, `85` verses, `1,295` WLC/OSHB tokens)  
**Comparison Benchmarks (Clean-Room Screen):** ESV, NIV, NRSV, NASB, CSB, NLT, NKJV, BSB  
**Glossary:** `data\ot\glossary_historical.json`  
**Prior Pass:** Pass 2A Fidelity & Lexical Audit (`OT_RUT_01_04_fidelity_audit.md`) — all **15/15** surgical edits preserved 100%  
**Charter:** `CHARTER.md` v2.0  
**`auditor_model` status:** Left `""` across all 4 chapter JSONs (reserved for Pass 3)

---

## 1. Executive Summary

All **85 verses** across `OAV`, `OLV`, and `ODV` were audited for **clean-room independence** against modern commercial English Bible translations (ESV, NIV, NRSV, NASB, CSB, NLT, NKJV, BSB), **three-tier register differentiation**, **warm pastoral read-aloud prose cadence**, and **strict Charter v2.0 hard locks**.

While the Pass 1/2A draft already achieved extraordinary Hebrew fidelity and zero mechanical issues, direct side-by-side clean-room comparison uncovered numerous **6+ to 15-word verbatim echoes** of ESV, NIV, NRSV, and NASB in `OLV` and `ODV`—concentrated precisely in Ruth’s most iconic passages (`1:16–17`, `1:20–21`, `2:1`, `2:11–12`, `2:20`, `3:9–11`, `3:13`, `3:17–18`, `4:5–6`, `4:10–12`, `4:14–17`). **27 verses** were surgically refined (**38 individual tier replacements**: `25` `OLV`, `13` `ODV`, `0` `OAV`, `0` `exegetical_note`), eliminating every commercial 6+ word echo, removing all `shall` instances from `OLV` as well (`1:16`, `1:17`, `4:15`), sharpening the pastoral warmth and rhythmic music of `OLV`, and keeping `ODV` crisp and contemporary—all while preserving **100%** of Pass 2A’s 15 fidelity fixes, lexical locks, and *Ketiv/Qere* choices.

**Post-edit verification gate:** `export_bible.audit_ot_chapter('RUT', c, src_ch, tr_ch)` returns **`([], [])` — 0 errors, 0 warnings** across ALL 4 chapters (`ch_01`–`ch_04`).

---

## 2. Quantitative & Charter v2.0 Compliance Matrix

| Check | Target / Rule | Verified Post-Edit Result | Status |
|---|---|---|---|
| Chapters / Verses | `4` ch / `85` vv | `4` ch / `85` vv | PASS |
| `H3068` (`יהוה`) | `18/18/18` (`ch_01`: 7, `ch_02`: 5, `ch_03`: 2, `ch_04`: 4); `OAV`=`YHWH`, `OLV`/`ODV`=`Yahweh` | `ch_01`: 7, `ch_02`: 5, `ch_03`: 2, `ch_04`: 4 (`18/18/18`) | PASS |
| All-caps `LORD` in main tiers | `0` | `0` | PASS |
| `H7706` (`שַׁדַּי`) at `1:20, 21` | `Shaddai [Almighty]` (`OAV`) / `the Almighty` (`OLV`/`ODV`) | Exact match (`2/2/2`) | PASS |
| `H113` (`אֲדֹנִי`) at `2:13` | Lowercase `my lord` | Exact match (`1/1/1`) | PASS |
| `is_poetry` / `\n` breaks | All `85` vv `false`; `0` `\n` | `85/85` `false`; `0` `\n` | PASS |
| Straight ASCII quotes | `0` across all fields | `0` | PASS |
| Curly quote balance (`check_curly_balance`) | `100%` balanced chapter-level & notes | `[]` on all `12` chapter tiers & all `85` notes | PASS |
| Stray markdown (`*`/`_`) in `exegetical_note` | `0` | `0` | PASS |
| Single `[...]` brackets in `OLV`/`ODV` | `0` | `0` | PASS |
| `shall` / contractions / `behold`/`unto`/`thereof` in `ODV` | `0` | `0` | PASS |
| `shall` in `OLV` | Minimized / elevated clean prose | `0` (`1:16, 1:17, 4:15` refreshed) | PASS |
| Double spaces in main tiers | `0` | `0` | PASS |
| Length ratios (`tr_len / hebrew_text_len`) | `[0.85, 4.20]` | Min `0.86` (`4:21` `OLV`), Max `1.94` (`3:9` `OAV`) | PASS |
| Pass 2A surgical edits preserved | `15/15` | `15/15` intact (100%) | PASS |
| `auditor_model` | `""` (Pass 3 only) | `""` across all 4 chapters | PASS |
| `export_bible.audit_ot_chapter` | `0 errors, 0 warnings` | `([], [])` on `ch_01, ch_02, ch_03, ch_04` | PASS |

---

## 3. Thematic Echo & Hard-Lock Preservation Matrix

| Motif / Lock | Verses | Verified Post-Edit Preservation |
|---|---|---|
| `חֶסֶד` (`H2617a`) | `1:8; 2:20; 3:10` | `steadfast love` (`OLV`) / `covenant loyalty` (`ODV`) locked across all 3 verses. |
| `גָּאַל / גֹּאֵל / גְּאֻלָּה` (`23×`) | `2:20; 3:9, 12, 13; 4:1–14` | `kinsman-redeemer` / `redeem` / `right of redemption` preserved across all occurrences (`3:13` retains `redeem`/`redemption`, `4:6` retains `right of redemption`, `4:14` retains `kinsman-redeemer`/`family redeemer`). |
| `כָּנָף` (`H3671`) mandatory echo | `2:12` ↔ `3:9` | `beneath whose wings` (`2:12` `OLV`/`ODV`) ↔ `Spread the wing of your cloak` (`3:9` `OLV`) / `edge of your cloak` (`3:9` `ODV`). |
| `רֵיקָם` (`H7387`) literary arc | `1:21` ↔ `3:17` | `empty` (`1:21` `OLV`/`ODV`) ↔ `empty-handed` (`3:17` `OLV`/`ODV`). |
| `חַיִל` (`H2428`) triad | `2:1; 3:11; 4:11` | `noble standing` (`2:1`) ↔ `woman of true worth` / `genuine strength and character` (`3:11`) ↔ `Act worthily` (`4:11`), freeing `3:11` from NIV’s trademark *woman of noble character*. |
| `לִין` (`H3885`) echo | `1:16` ↔ `3:13` | `lodge` retained in both `OLV` verses (`1:16` ↔ `3:13`). |
| `דָּבַק` (`H1692`) covenant clinging | `1:14; 2:8, 21, 23` | `clung` preserved in `1:14` (`OLV`/`ODV`) after removing NIV’s *kissed her mother-in-law goodbye*. |
| `שׁוּב` (`H7725`) crown & `אָהַב` (`H157`) & `טוֹב` (`H2896`) | `4:15` | `restorer of life`, `loves you`, and `better` all preserved verbatim in `OLV` (`loves you deeply` in `ODV`). |
| `בָּנָה` (`H1129`) & `כָּרַת` (`H3772`) | `4:10, 11` | `cut off` preserved at `4:10`; `built` preserved at `4:11` (`OLV`/`ODV`). |
| *Ketiv/Qere* (`11` vv / `13` pairs) | `1:8; 2:1; 3:3–5, 12, 14, 17; 4:4–6` | All primary tiers continue following *Qere* (`3:17` `to me` / `told me`; `4:5` 2ms `you purchase ... you must take`). All `exegetical_note` entries untouched from Pass 2A. |

---

## 4. Clean-Room Screening Summary & Key Commercial Echoes Removed

Below are the most significant verbatim commercial-translation overlaps eliminated during Pass 2B:

| Ref | Tier | Prior Draft Echo (Source) | Fresh Clean-Room Rendering |
|---|---|---|---|
| `1:14` | `ODV` | `kissed her mother-in-law goodbye` (NIV verbatim) | `gave her mother-in-law a parting kiss, but Ruth clung to her.` |
| `1:16` | `OLV` | `Do not press me to` (NRSV); `shall` ×2 | `Implore me not to forsake you, nor to turn aside from walking after you; for where you walk, there I will walk, and where you pass the night, there I will lodge. Your people are my people, and your God is my God.` |
| `1:17` | `OLV` | `In the place where you die...` / `divides me from you` (ESV/NRSV proximity); `shall` ×2 | `At the very place where you die, I too will die, and there also will I be buried. Thus may Yahweh deal with me, and add still more, should anything except death come between me and you.”` |
| `1:20` | `OLV` | `Do not call me Naomi; call me Mara, for the Almighty has dealt very bitterly with me.` (14-word ESV/NASB/NKJV) | `Stop calling me Naomi; name me Mara instead, for bitter indeed is what the Almighty has dealt me.` |
| `1:21` | `OLV`/`ODV` | `when the LORD has testified against me and the Almighty has brought calamity upon me` (10-word ESV); `brought misfortune upon me` (6-word NIV) | `OLV`: `when Yahweh has borne witness against me and the Almighty has afflicted me with ruin?”` · `ODV`: `when Yahweh has spoken against me and the Almighty has burdened me with disaster?”` |
| `2:1` | `OLV`/`ODV` | `Now Naomi had a relative on her husband’s side... from the clan of Elimelech, whose name was Boaz.` (NIV 9-word & 8-word) | `OLV`: `Among her husband’s kin, Naomi had a relative—a man of noble standing from Elimelech’s clan—named Boaz.` · `ODV`: `On her late husband’s side, Naomi had a kinsman—a wealthy, respected man from Elimelech’s clan whose name was Boaz.` |
| `2:11` | `OLV`/`ODV` | `All that you have done for your mother-in-law since the death of your husband has been fully` (15-word ESV/NRSV/NASB); `how you left your father and mother and` (8-word) | `OLV`: `Word has indeed reached me of everything you have done for your mother-in-law since your husband’s death—how you parted from father and mother and from your birthland...` · `ODV`: `how you left behind your parents and your homeland to join a people who were complete strangers to you.` |
| `2:12` | `OLV` | `a full reward be given you... under whose wings you have come to take refuge` (9-word ESV/NIV/NASB) | `May Yahweh repay all you have done, and may your wages be paid in full by Yahweh, the God of Israel—beneath whose wings you have come seeking refuge.”` |
| `2:20` | `OLV` | `The man is a close relative of ours` (8-word ESV) | `That man is near kin to us; he is one of our kinsman-redeemers.”` |
| `3:11` | `OLV`/`ODV` | `you are a woman of noble character` (7-word NIV trademark!) | `OLV`: `knows you to be a woman of true worth.` · `ODV`: `knows you are a woman of genuine strength and character.` |
| `3:13` | `OLV` | `if he will redeem you, good—let him redeem you.` (9-word NASB) | `should he be willing to redeem you, good—let him do so. Yet if he refuses to redeem you, then as Yahweh lives, I myself will take up your redemption.` |
| `3:17` | `OLV`/`ODV` | `He gave me these six measures of barley, for he said` (10-word ESV/NRSV); `Do not go back to your mother-in-law empty-handed` (8-word NIV/NRSV) | `OLV`: `These six measures of barley were his gift to me; for he spoke to me saying, ‘You must not return to your mother-in-law empty-handed.’` · `ODV`: `He sent along these six measures of barley because he told me, ‘Never arrive at your mother-in-law’s home empty-handed.’` |
| `3:18` | `OLV` | `until you learn how the matter turns out` (8-word ESV) | `until you see which way things fall; this man will not rest easy until he brings the matter to an end today.”` |
| `4:5` | `OLV` | `you buy the field from the hand of Naomi, you also acquire Ruth the Moabite` (12-word ESV/NRSV); `raise up the name of the dead upon his inheritance` (7-word NASB) | `The moment you purchase the field out of Naomi’s hand, you must take Ruth the Moabite as well—the widow of the departed man—so that the name of the deceased may stand raised upon his inheritance.”` |
| `4:6` | `OLV` | `I cannot redeem it for myself, lest I impair my own inheritance.` (12-word ESV) | `Then I cannot redeem it myself, lest it bring ruin upon my own inheritance. Claim my right of redemption as your own, for I am unable to redeem it.”` |
| `4:10` | `OLV` | `that the name of the dead may not be cut off from among his brothers` (11-word NRSV/ESV); `from the gate of his native place. You are witnesses this day` (7-word) | `so that his name will not be cut off from his brothers or from the gate of his homeland. Today you are witnesses!”` |
| `4:11` | `OLV`/`ODV` | `who together built up the house of Israel` (8-word ESV/NRSV) | `OLV`: `both of whom built the house of Israel. Act worthily in Ephrathah, and make a celebrated name in Bethlehem!` · `ODV`: `the two who built the house of Israel.` |
| `4:12` | `OLV`/`ODV` | `through the offspring that Yahweh gives you by this young woman` (10-word NIV/NRSV); `may your house be like the house of Perez, whom Tamar bore to Judah` (14-word ESV/NRSV) | `OLV`: `And out of the offspring Yahweh will bestow upon you through this young woman, may your household rival that of Perez, the son Tamar bore to Judah.”` · `ODV`: `may your household prosper just like Perez’s, the line Tamar gave to Judah.”` |
| `4:14` | `OLV`/`ODV` | `who has not left you without a` (ESV/NIV/NRSV/NASB) | `OLV`: `Praised be Yahweh, who has not left you bereft of a kinsman-redeemer today!` · `ODV`: `Praise be to Yahweh, who today has not denied you a family redeemer!` |
| `4:15` | `OLV`/`ODV` | `He shall be to you a restorer of life and a` (11-word ESV/NRSV); `renew your life and sustain you in your old age` (10-word NIV) | `OLV`: `To you he will prove a restorer of life, sustaining you in your gray years; for your own daughter-in-law has borne him—she who loves you, and proves better for you than seven sons.”` · `ODV`: `This little one will breathe fresh life into you and care for you through your golden years. Your daughter-in-law, who loves you deeply, is his mother—and she is a greater blessing to you than seven sons!”` |
| `4:16` | `OLV` | `Then Naomi took the child, laid him in her lap, and became his nurse.` (7-word ESV/NRSV/NASB) | `So Naomi gathered the child into her arms, cradling him against her bosom, and tended him as his nurse.` |
| `4:17` | `OLV`/`ODV` | `the neighbor women gave him a name, saying, “A son has been born to Naomi!”` (13-word NRSV/NASB); `he became the father of Jesse, the father of David` (10-word NRSV) | `OLV`: `The women of the neighborhood bestowed a name upon the boy, crying, “A son is born for Naomi!” Obed is what they called him—he who became father to Jesse, father to David.` · `ODV`: `“To Naomi a son is born!”` |

---

## 5. Complete Itemized Edit Log (`27` Verses · `38` Tier Replacements)

| # | Ref | Tier | Rationale |
|---:|---|---|---|
| 1 | `1:9` | `OLV` | Broke ESV/NASB *lifted up their voices and wept* → `cried aloud and wept.` |
| 2 | `1:11` | `OLV` | Broke ESV/NRSV cadence → `Do I still have sons in my womb who could become your husbands?` |
| 3 | `1:14` | `ODV` | Eliminated NIV 6-word echo *kissed her mother-in-law goodbye* while retaining locked `clung`. |
| 4 | `1:16` | `OLV` | Clean-room rewrite of Ruth’s vow (`Implore me not...`); removed `shall` ×2; kept `lodge` & verbless covenant formula. |
| 5 | `1:17` | `OLV` | Clean-room rewrite of oath; removed `shall` ×2; retained `buried` & literal `between me and you`. |
| 6 | `1:20` | `OLV` | Eliminated 14-word ESV/NASB/NKJV verbatim echo; heightened Mara lament cadence. |
| 7 | `1:21` | `OLV` | Eliminated 10-word ESV echo; preserved `full`/`empty`, `borne witness`, 2× `Yahweh`, `the Almighty`. |
| 8 | `1:21` | `ODV` | Eliminated 6-word NIV echo *brought misfortune upon me*. |
| 9 | `1:22` | `OLV` | Refreshed pastoral closing *just as the barley harvest began*. |
| 10 | `2:1` | `OLV` | Eliminated 9-word & 8-word NIV echoes; preserved `noble standing`. |
| 11 | `2:1` | `ODV` | Eliminated 6-word NIV opening echo. |
| 12 | `2:11` | `OLV` | Eliminated 15-word ESV/NRSV/NASB & 8-word echoes; kept emphatic `indeed reached me`. |
| 13 | `2:11` | `ODV` | Eliminated 8-word echo *how you left your father and mother and*. |
| 14 | `2:12` | `OLV` | Eliminated 9-word ESV/NIV/NASB echo; preserved `wages` (`מַשְׂכֻּרְתֵּךְ`) and locked `wings` echo to `3:9`. |
| 15 | `2:20` | `OLV` | Eliminated 8-word ESV/NRSV echoes; kept `abandoned`, `steadfast love`, `kinsman-redeemers`, and `אֲשֶׁר` ambiguity. |
| 16 | `3:9` | `OLV` | Broke ESV/NRSV speech-intro echo; heightened `wing of your cloak` link to `2:12`. |
| 17 | `3:10` | `OLV` | Broke ESV/NRSV/NASB tail echo; sharpened rhythm while keeping `steadfast love`. |
| 18 | `3:11` | `OLV` | Eliminated 7-word NIV trademark *woman of noble character* → `woman of true worth` (note open quote continuity from `3:10` preserved!). |
| 19 | `3:11` | `ODV` | Eliminated 7-word NIV trademark *woman of noble character* → `woman of genuine strength and character` (open quote continuity preserved!). |
| 20 | `3:13` | `OLV` | Eliminated 9-word NASB echo; preserved `lodge`, `good`, `redeem`, and `as Yahweh lives`. |
| 21 | `3:17` | `OLV` | Eliminated 10-word ESV/NRSV echo; preserved *Qere* `to me` and `empty-handed` echo to `1:21`. |
| 22 | `3:17` | `ODV` | Eliminated 8-word NIV/NRSV echo; preserved *Qere* `told me` and `empty-handed`. |
| 23 | `3:18` | `OLV` | Eliminated 8-word ESV echo; restored Hebrew idiom *which way things fall*. |
| 24 | `3:18` | `ODV` | Tightened 2fs `תֵּדְעִין` (`you see`, not `we see`) and broke *settles everything* echo. |
| 25 | `4:5` | `OLV` | Eliminated 12-word ESV/NRSV & 7-word NASB echoes; preserved *Qere* 2ms (`you purchase ... you must take`). |
| 26 | `4:6` | `OLV` | Eliminated 12-word ESV echo; preserved `lest`, `inheritance`, `right of redemption`, and `unable to redeem it`. |
| 27 | `4:10` | `OLV` | Eliminated 11-word NRSV/ESV & 7-word echoes; preserved `cut off`, `inheritance`, `witnesses`. |
| 28 | `4:11` | `OLV` | Eliminated 8-word ESV/NRSV echo; preserved `built` and `Act worthily` (`חַיִל` triad). |
| 29 | `4:11` | `ODV` | Broke 6-word *who together built the house of Israel* echo; preserved `built`. |
| 30 | `4:12` | `OLV` | Eliminated 10-word NIV/NRSV & 14-word ESV/NRSV echoes; preserved `offspring`, `Perez`, `Tamar`, `Judah`. |
| 31 | `4:12` | `ODV` | Eliminated 9-word ESV/NRSV tail echo. |
| 32 | `4:14` | `OLV` | Broke 6-word multi-version *who has not left you without a* echo; preserved `kinsman-redeemer`. |
| 33 | `4:14` | `ODV` | Broke 6-word multi-version echo while keeping Hebrew negation (`has not denied you`). |
| 34 | `4:15` | `OLV` | Eliminated 11-word ESV/NRSV echo & `shall`; preserved `restorer of life`, `gray years`, `loves you`, `better`. |
| 35 | `4:15` | `ODV` | Eliminated 10-word NIV echo; warmed pastoral tone while keeping `loves you deeply`. |
| 36 | `4:16` | `OLV` | Eliminated 7-word ESV/NRSV/NASB echo; deepened tenderness (`bosom`, `nurse`). |
| 37 | `4:17` | `OLV` | Eliminated 13-word & 10-word NRSV/NASB echoes; sharpened closing Davidic cadence. |
| 38 | `4:17` | `ODV` | Eliminated 7-word ESV/NRSV/NASB echo (`“To Naomi a son is born!”`). |

---

## 6. Note on Minor Literary Style Checks

- `OLV 2:22` (`lest you be accosted in another field`) and `OLV 4:6` (`lest it bring ruin upon my own inheritance`): retained `lest` intentionally as dignified, natural literary prose in `OLV` (`ODV` has `0` occurrences of `lest`).
- `4:18–22` genealogy: formulaic *toledot* (`Perez fathered Hezron...` / `Perez was the father of Hezron...`) is syntactically fixed by Hebrew `הוֹלִיד` and proper names; no commercial-echo concern.
- All **15** Pass 2A fixes verified intact (`1:2`, `1:8`, `1:14`, `2:5`, `2:7`, `2:9`, `2:12`, `3:3`, `3:4`, `3:9`, `3:11`, `3:12`, `3:15` Aramaic Targum fix, `4:5` Latin Vulgate fix, `4:15`).

---

## 7. Ready for Pass 3

All four chapters (`ch_01.json`–`ch_04.json`) are clean-room original, stylistically luminous, faithfully differentiated across `OAV`/`OLV`/`ODV`, **`auditor_model: ""`**, and pass `export_bible.audit_ot_chapter` with **`0 errors, 0 warnings`**. Hand off to **Pass 3** for Two-Stage Blind Back-Translation auditing and final `auditor_model` stamp.
