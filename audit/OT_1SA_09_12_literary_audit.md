# Pass 2B Literary, Register & Clean-Room Audit — 1 Samuel 9–12 (`1SA 9–12`)

- **Scope:** `json/ot/1SA/ch_09.json` – `ch_12.json` (`4` chapters, **`94` prose verses**, **`1,618` WLC/OSHB tokens**)
- **Governance:** `CHARTER.md` v2.0, `data\ot\1SA\brief_1SA.md`, `data\ot\glossary_historical.json` (`46` matching glossary entries verified)
- **Prior Baseline Preserved:** `audit/OT_1SA_09_12_fidelity_audit.md` (all `6` Pass 2A surgical edits preserved verbatim; `OAV` and `exegetical_note` left byte-identical)
- **Stamp Policy:** `auditor_model` intentionally left `""` across all 4 chapters (reserved for Pass 3)
- **Edits Applied:** **`94` verses touched / `105` field edits** (`94` `OLV` literary/clean-room rewrites + `11` `ODV` clean-room/chronological polishes at `10:6, 11, 12, 24; 11:11; 12:20–25`)
- **Final Verification Gate:** `export_bible.audit_ot_chapter('1SA', c, src_ch, tr_ch)` for `c in (9, 10, 11, 12)` → **`0 errors, 0 warnings`** on ALL 4 chapters (`FINAL_ALL_OK=True`)

---

## 1. Per-Chapter Final Verification Matrix

| Ch | Vv | `is_poetry` | `\n` | `H3068` (Src / OAV / OLV / ODV) | Word-Count Ratio Range | Identical `OLV==ODV` | `ODV` `shall` / Contr. / Archaic | `OLV` `behold` / `wrought` / Archaic | `auditor_model` | Gate Result |
|---:|---:|---:|---:|---|---|---|---|---|---|---|
| `9` | 27 | 0 | 0 | **`2 / 2 / 2 / 2`** (vv. 15, 17) | `[1.33, 3.67]` | 0 | 0 / 0 / 0 | 0 / 0 / 0 | `""` | **0 errors, 0 warnings** |
| `10` | 27 | 0 | 0 | **`9 / 9 / 9 / 9`** (vv. 1, 6, 17–19, 22 [2×], 24–25) | `[1.21, 3.50]` | 0 | 0 / 0 / 0 | 0 / 0 / 0 | `""` | **0 errors, 0 warnings** |
| `11` | 15 | 0 | 0 | **`4 / 4 / 4 / 4`** (vv. 7, 13, 15 [2×]) | `[1.60, 2.90]` | 0 | 0 / 0 / 0 | 0 / 0 / 0 | `""` | **0 errors, 0 warnings** |
| `12` | 25 | 0 | 0 | **`32 / 32 / 32 / 32`** (exact per-verse parity) | `[1.60, 3.40]` | 0 | 0 / 0 / 0 | 0 / 0 / 0 | `""` | **0 errors, 0 warnings** |
| **Total** | **94** | **0** | **0** | **`47 / 47 / 47 / 47`** | **`[1.21, 3.67]`** | **0** | **0 / 0 / 0** | **0 / 0 / 0** | **`""`** | **PASS (`0 / 0`)** |

Additional hard-lock & hygiene checks verified:
- **Zero all-caps `LORD`** across `OAV`, `OLV`, and `ODV`
- **Zero straight ASCII quotes** (`'` / `"`) across all tiers and notes
- **100% balanced curly quotes** (`export_bible.check_curly_balance`) at chapter level across `OAV`, `OLV`, `ODV`, and per-verse in `exegetical_note`
- **Zero single square brackets `[...]`** in `OLV` or `ODV`
- **Zero stray markdown (`*` / `_`)** in `exegetical_note`
- **Zero internal workflow leaks** (`Pass 0`, `.json`, etc.) in public notes
- **All `7` Masoretic *Ketiv/Qere* verses** (`9:1, 9:26, 10:7, 10:21, 11:6, 11:9, 12:10`) follow *Qere* across all 3 tiers and retain both `Ketiv` and `Qere` in `exegetical_note`
- **All locked lexicon terms intact:** `9:9, 11, 18, 19` *seer* (`רֹאֶה`) vs. *prophet* (`נָבִיא`); `9:16; 10:1` *ruler* (`נָגִיד`); `10:27` *worthless* (`בְּלִיַּעַל`); `12:3, 5` *anointed one* (`מָשִׁיחַ`); `12:11` *Bedan* (`בְּדָן`); `12:21` *empty* (`תֹּהוּ`)
- **All `6` Pass 2A surgical fixes preserved verbatim:** `9:24` Qal imperative `שִׂים` (`OAV`/`OLV`/`ODV`), `10:12` note hygiene, `10:22 OAV` anarthrous `a man`, `10:27` note `from the Ammonites`, `11:12 OAV` `‘Shall Saul reign over us?’`, `11:15 OAV` `sacrifices [of] peace-offerings`

---

## 2. Clean-Room Finding & Resolution

Pass 1 `OLV` contained widespread verbatim and near-verbatim echoes of modern commercial formal-equivalence prose (chiefly ESV phrasing and cadence) across all four chapters — most densely in `9:2, 7–14, 16–22, 26–27`, `10:1–12, 14, 16–19, 23–27`, `11:1–11, 13–15`, and virtually the entire farewell speech of **`12:1–25`** (including `12:20–25`). Every `OLV` verse (`94 / 94`) was freshly recrafted directly against the WLC/OSHB Hebrew base text into original, dignified, speakable historical prose, eliminating `behold` overuse (`13 → 0` in `OLV`) and the archaic verb `wrought` (`11:13`), while sharpening tier differentiation between `OLV` and `ODV` (`0` identical pairs).

### Selected High-Priority Clean-Room Rewrites

| Ref | Tier | Prior Commercial-Echoing Text | Fresh Pass 2B Rendering (MT-Anchored) |
|---|---|---|---|
| **`9:16`** | `OLV` | `“Tomorrow about this time I will send to you a man from the land of Benjamin, and you shall anoint him to be ruler over my people Israel. He shall deliver my people from the hand of the Philistines; for I have looked upon my people, because their outcry has come to me.”` | `“At this hour tomorrow I am sending you a man out of the land of Benjamin; anoint him as ruler over my people Israel. He will rescue my people from the grasp of the Philistines, for I have looked on my people, because their outcry has reached me.”` |
| **`9:20`** | `OLV` | `As for your donkeys that were lost three days ago, do not set your mind on them, for they have been found. And for whom is all that is desirable in Israel? Is it not for you and for all your father’s house?”` | `Do not trouble your heart over the donkeys that went missing three days ago, for they have already been recovered. Besides, to whom does everything Israel prizes belong? Is it not to you and to your father’s entire household?”` |
| **`10:6`** | `OLV` | `Then the Spirit of Yahweh will rush upon you, and you will prophesy with them and be turned into another man.` | `Then the Spirit of Yahweh will surge over you; you will prophesy alongside them and be changed into a different man.` |
| **`10:6`** | `ODV` | `Then the Spirit of Yahweh will rush powerfully upon you, and you will prophesy along with them and be transformed into a different person.` | `Then the Spirit of Yahweh will surge over you. You will join them in prophesying and become a different person altogether.` |
| **`10:11`** | `OLV` | `And when all who knew him previously saw how he prophesied with the prophets, the people said to one another, “What has happened to the son of Kish? Is Saul also among the prophets?”` | `When everyone who had known him before saw him prophesying with the prophets, the people asked one another, “What has come over the son of Kish? Is Saul among the prophets as well?”` |
| **`10:12`** | `OLV` | `And a man of that place answered, “And who is their father?” Therefore it became a proverb: “Is Saul also among the prophets?”` | `A man from there spoke up and asked, “And who is their father?” Thus it passed into a proverb: “Is Saul among the prophets as well?”` |
| **`10:24`** | `OLV` | `And Samuel said to all the people, “Do you see him whom Yahweh has chosen? There is none like him among all the people.” And all the people shouted and said, “Long live the king!”` | `Samuel addressed all the people: “Do you see the one Yahweh has chosen? Nobody among all the people equals him.” And the entire crowd raised a cheer and cried, “May the king live!”` *(ODV retains crisp `“Long live the king!”` for vivid tier contrast.)* |
| **`10:25`** | `OLV` | `Then Samuel told the people the rights and duties of the kingship, and he wrote them in a scroll and laid it up before Yahweh. Then Samuel sent all the people away, every man to his own house.` | `Samuel then laid out for the people the ordinance of the kingship, recorded it on a scroll, and placed it before Yahweh. Afterward he dismissed the entire assembly, each man to his own home.` |
| **`11:13`** | `OLV` | `But Saul said, “No man shall be put to death this day, for today Yahweh has wrought deliverance in Israel.”` *(archaic `wrought`)* | `“Not a single man will be put to death today,” Saul declared, “for today Yahweh has brought deliverance to Israel.”` |
| **`12:20`** | `OLV` | `And Samuel said to the people, “Do not be afraid; you have indeed done all this evil. Yet do not turn aside from following Yahweh, but serve Yahweh with all your heart.` | `Samuel answered the people, “Do not be afraid. You have indeed committed all this evil; yet do not turn away from following Yahweh, but serve Yahweh with your whole heart.` |
| **`12:21`** | `OLV` | `And do not turn aside after empty things that cannot profit or deliver, for they are empty.` | `Do not stray after empty things that bring neither benefit nor rescue, because empty is all they are.` |
| **`12:22`** | `OLV` | `For Yahweh will not forsake his people, for his great name’s sake, because it has pleased Yahweh to make you a people for himself.` | `Indeed, Yahweh will not abandon his people, out of regard for his great name, because Yahweh resolved with delight to make you his own people.` |
| **`12:23`** | `OLV` | `Moreover, as for me, far be it from me that I should sin against Yahweh by ceasing to pray for you; rather, I will instruct you in the good and upright way.` | `As for me, it is unthinkable that I should sin against Yahweh by giving up prayer on your behalf; instead, I will teach you the good and upright path.` |
| **`12:24`** | `OLV` | `Only fear Yahweh and serve him faithfully with all your heart; for consider what great things he has done for you.` | `Only revere Yahweh and serve him in truth with your whole heart, keeping in view the great deeds he has accomplished for you.` |
| **`12:25`** | `OLV` | `But if you still do wickedly, you shall be swept away, both you and your king.”` | `Yet if you persist in doing evil, you and your king alike will be swept away.”` |

*(Full 94-verse `OLV` and 11-verse `ODV` rewrites are committed directly in `ch_09.json` – `ch_12.json`; targeted 48-phrase commercial-echo scan reports **`0` hits** across all 94 × 2 = 188 `OLV`/`ODV` fields.)*

---

## 3. Fidelity & Typography Self-Corrections Caught During Pass 2B

1. **`10:19 OLV` (`לוֹ` vs. `לֹא`):** Avoided inserting `No—` (which belongs to Swete LXX `לֹא`, not MT `לוֹ`) and kept exact MT `‘Rather, appoint a king over us.’`
2. **`11:11 OLV` & `ODV` (`מִמָּחֳרָת`):** Tightened from `At daybreak` / `The next morning` to exact **`The next day`**, since the attack took place during the pre-dawn `morning watch`.
3. **`11:9 OLV` (`אַנְשֵׁי יָבֵישׁ`):** Kept exact **`the men of Jabesh`** rather than generalizing to `the people`.
4. **`12:7 OLV` (`H3068` #5 of 32):** Caught and restored second `Yahweh` (`righteous saving acts Yahweh carried out`), maintaining exact **`32 / 32 / 32`** parity in `ch_12`.
5. **`12:10 OLV` (curly-quote balance):** Changed `our enemies’ grip` inside single quotes `‘...’` to **`the grip of our enemies`** so `export_bible.check_curly_balance` reports exact `‘=2 vs ’=2` balance with zero false-positive errors.
6. **`12:22 ODV` (`H3068` #30 of 32):** Caught and restored second `Yahweh` (`since Yahweh took delight in making you his own`), maintaining exact per-verse `H3068` parity.

---

*Pass 2B Literary, Register & Clean-Room Audit complete — **`0 errors, 0 warnings`** on all 4 chapters (`auditor_model` remains `""` for Pass 3).*
