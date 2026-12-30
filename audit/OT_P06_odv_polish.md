# OT Batch P06 — Exodus 1–10 `ODV` (`dynamic`) Copyedit Audit

**Scope:** `json/ot/EXO/ch_01.json` through `ch_10.json` (10 chapters, 274 verses; 97 verses edited).  
**Division Glossary:** `reader\data\PENTATEUCH_glossary.json`  
**Source Hebrew:** `data\ot\EXO\ch_01.json`–`ch_10.json`  
**Verifier:** `export_bible.audit_ot_chapter("EXO", ch, src, tr)`

---

## 1. Before / After Non-`dynamic` SHA-256

All non-`dynamic` fields (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, and chapter/verse metadata) were stripped of `dynamic`, serialized deterministically (`ensure_ascii=False, sort_keys=True`), and hashed before and after editing.

- **Before SHA-256:** `c09e8dce903986705f8a1a75640fcbdf9c5b27c222fb05143cb3c364dec6c26c`
- **After SHA-256:** `c09e8dce903986705f8a1a75640fcbdf9c5b27c222fb05143cb3c364dec6c26c`
- **Status:** **100% IDENTICAL** (`MATCH = True`)

---

## 2. Per-Chapter Quantitative Metrics Table

| Chapter | Verses | Edited | OLV | ODV Before | ODV After | Delta vs Before | Delta vs OLV | Ratio Min–Max | `;` | `—` | `>=32w` | Verifier (`errs / warns`) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EXO 1 | 22 | 12 | 412 | 412 | 386 | -26 | -26 | 1.24–2.18 | 0 | 0 | 0 | 0 / 0 |
| EXO 2 | 25 | 5 | 600 | 591 | 586 | -5 | -14 | 1.00–2.22 | 0 | 0 | 0 | 0 / 0 |
| EXO 3 | 22 | 10 | 737 | 696 | 664 | -32 | -73 | 1.19–2.33 | 0 | 0 | 0 | 0 / 0 |
| EXO 4 | 31 | 8 | 822 | 824 | 809 | -15 | -13 | 1.30–2.71 | 0 | 0 | 0 | 0 / 0 |
| EXO 5 | 23 | 9 | 564 | 594 | 555 | -39 | -9 | 1.25–2.25 | 0 | 0 | 0 | 0 / 0 |
| EXO 6 | 30 | 8 | 668 | 631 | 623 | -8 | -45 | 0.90–2.25 | 0 | 0 | 0 | 0 / 0 |
| EXO 7 | 29 | 8 | 736 | 737 | 704 | -33 | -32 | 1.00–3.00 | 0 | 0 | 0 | 0 / 0 |
| EXO 8 | 28 | 10 | 790 | 790 | 753 | -37 | -37 | 1.27–2.50 | 0 | 0 | 0 | 0 / 0 |
| EXO 9 | 35 | 13 | 904 | 913 | 854 | -59 | -50 | 1.00–3.00 | 0 | 0 | 0 | 0 / 0 |
| EXO 10 | 29 | 14 | 847 | 822 | 772 | -50 | -75 | 1.08–2.05 | 0 | 0 | 0 | 0 / 0 |
| **Total** | **274** | **97** | **7080** | **7010** | **6706** | **-304** | **-374** | **0.90–3.00** | **0** | **0** | **0** | **0 / 0** |

Baseline before polish: `; = 17`, `— = 36`, `>=32w = 16`, `ODV = 7,010` words (`-70` vs `OLV`).  
After polish: `; = 0`, `— = 0`, `>=32w = 0`, `ODV = 6706` words (`-304` vs before, **`-374` vs `OLV`**). Every individual chapter is now crisper and tighter than `OLV`.

---

## 3. Notable Before / After Samples

### EXO 1:14
- **Before:** They made their lives miserable with grueling labor—making mortar and bricks and doing every kind of exhausting work in the fields—driving them ruthlessly in every task they imposed on them.
- **After:** They made their lives miserable with hard labor in mortar and bricks and every kind of field work. In all their forced labor, they drove them ruthlessly.

### EXO 1:16
- **Before:** He told them, “When you help the Hebrew women give birth, watch closely as they deliver on the birthing stool. If the baby is a boy, kill him; if it is a girl, let her live.”
- **After:** He told them, “When you help the Hebrew women give birth, watch closely at the birthing stool. If it’s a boy, kill him. If it’s a girl, let her live.”

### EXO 1:19
- **Before:** The midwives replied to Pharaoh, “Hebrew women are not like Egyptian women. They are so strong and vigorous that they give birth before the midwife even arrives.”
- **After:** The midwives replied to Pharaoh, “Hebrew women aren’t like Egyptian women. They’re vigorous and give birth before the midwife even arrives.”

### EXO 3:8
- **Before:** So I have come down to rescue them from the power of Egypt and to lead them up out of that land into a good and spacious land, a land flowing with milk and honey—the territory of the Canaanites, Hittites, Amorites, Perizzites, Hivites, and Jebusites.
- **After:** So I have come down to rescue them from Egypt’s power and bring them up to a good, spacious land. It is a land flowing with milk and honey, the home of the Canaanites, Hittites, Amorites, Perizzites, Hivites, and Jebusites.

### EXO 3:15
- **Before:** God also said to Moses, “Tell the Israelites, ‘Yahweh, the God of your ancestors—the God of Abraham, the God of Isaac, and the God of Jacob—has sent me to you.’ This is my eternal name, the name by which I am to be remembered through every generation.
- **After:** God also said to Moses, “Tell the Israelites, ‘Yahweh, the God of your ancestors, has sent me to you. He is the God of Abraham, the God of Isaac, and the God of Jacob.’ This is my name forever, the name by which I am to be remembered in every generation.

### EXO 5:2
- **Before:** Pharaoh replied, “Who is Yahweh, that I should obey him and let Israel go? I do not know Yahweh, and I certainly will not let Israel go.”
- **After:** Pharaoh replied, “Who is Yahweh, that I should obey him and let Israel go? I don’t know Yahweh, and I won’t let Israel go.”

### EXO 5:8
- **Before:** Even so, require them to make the same quota of bricks as before, and do not reduce it at all. They are lazy—that is why they keep crying out, ‘Let us go and offer sacrifices to our God.’
- **After:** Still, require the same quota of bricks as before. Do not reduce it. They’re lazy! That’s why they keep crying out, ‘Let us go and offer sacrifices to our God.’

### EXO 6:6
- **Before:** Therefore tell the Israelites, ‘I am Yahweh. I will bring you out from under the oppressive burdens of Egypt. I will rescue you from slavery to them, and I will redeem you with an outstretched arm and mighty acts of judgment.
- **After:** So tell the Israelites, ‘I am Yahweh. I will bring you out from under Egypt’s heavy burdens. I will rescue you from their slavery, and I will redeem you with an outstretched arm and mighty acts of judgment.

### EXO 7:19
- **Before:** Then Yahweh instructed Moses, “Tell Aaron, ‘Take your staff and stretch out your hand over all the waters of Egypt—its rivers, its canals, its marshes, and every pool and reservoir—so that they turn into blood.’ Blood will be everywhere throughout the land of Egypt, even inside wooden containers and stone jars.”
- **After:** Then Yahweh said to Moses, “Tell Aaron, ‘Take your staff and stretch out your hand over Egypt’s waters: its rivers, canals, marshes, and every reservoir, so they turn into blood.’ There will be blood throughout Egypt, even in wooden vessels and stone jars.”

### EXO 8:5
- **Before:** Moses replied to Pharaoh, “I give you the honor of setting the time: when would you like me to pray for you, your officials, and your people, so that the frogs are cleared away from you and your homes and left only in the Nile?”
- **After:** Moses replied, “You have the honor of setting the time. When should I pray for you, your officials, and your people? Then the frogs will leave you and your homes and remain only in the Nile.”

### EXO 8:22
- **Before:** Moses answered, “That would not be right, because the sacrifices we offer to Yahweh our God are deeply detestable to the Egyptians. If we offer sacrifices that the Egyptians consider offensive right before their eyes, will they not stone us to death?
- **After:** Moses answered, “That wouldn’t be right. The sacrifices we offer to Yahweh our God are detestable to the Egyptians. If we offer them right before their eyes, won’t they stone us?

### EXO 9:14
- **Before:** This time I am about to unleash the full force of my plagues against you personally, as well as against your officials and your people, so that you will know that there is no one like me in all the earth.
- **After:** This time I will unleash all my plagues against you, your officials, and your people. Then you will know that there is no one like me in all the earth.

### EXO 10:6
- **Before:** They will swarm into your palaces, the homes of all your officials, and the houses of every Egyptian—a disaster worse than anything your ancestors or their ancestors have ever seen, from the day they first settled in the land until today.’” Then Moses turned around and walked out from Pharaoh’s presence.
- **After:** They will fill your palace, the homes of your officials, and every Egyptian house. Neither your ancestors nor theirs have ever seen anything like it, from the day they settled in this land until today.’” Then Moses turned and left Pharaoh’s presence.

### EXO 10:26
- **Before:** Our livestock must come with us too; not a single hoof will be left behind. We must choose animals from our own herds and flocks to worship Yahweh our God, and we will not know what Yahweh requires for worship until we arrive there.”
- **After:** Our livestock must come with us too. Not a single hoof will be left behind! We must take animals from them to worship Yahweh our God, and we won’t know what Yahweh requires until we get there.”

---

## 4. Verifier & Gate Results

| Gate | Requirement | Result | Status |
|---|---|---|---|
| `export_bible.audit_ot_chapter` | `errs=[], warns=[]` on all 10 chapters | `0 errs / 0 warns` | PASS |
| Non-`dynamic` SHA-256 | 100% identical before & after | `c09e8dce903986705f8a1a75640fcbdf9c5b27c222fb05143cb3c364dec6c26c` | PASS |
| OT Ratio Band | Strictly within `[0.85, 4.20]` | `0.90–3.00` | PASS |
| Semicolons (`;`) | Target `0` | `0` (down from `17`) | PASS |
| Em-dashes (`—`) | Target `0` | `0` (down from `36`) | PASS |
| Long sentences (`>=32w`) | Target `0` | `0` (down from `16`) | PASS |
| Curly Quotes (`“ ”` / `‘ ’`) | Balanced across every chapter | `0` errors | PASS |
| Straight ASCII quotes (`'` / `"`) | `0` | `0` | PASS |
| Single brackets (`[...]`) | `0` | `0` | PASS |
| Markdown italics (`*` / `_`) | `0` | `0` | PASS |
| Unicode NFC clean | `0` non-NFC verses | `0` | PASS |
| Divine Name Lock (`H3068`/`H3069`) | Must contain `Yahweh` | `0` missing | PASS |
| No all-caps `LORD` | `0` | `0` | PASS |
| Poetry `\n` parity | Exact match to `literary` | `0` mismatches (`0` poetry verses in EXO 1–10) | PASS |
| Theological & Hardening Locks | `3:14` `I AM WHO I AM`, `6:2–8` covenant precision, hardening agency preserved (`4:21`, `7:3, 13, 14, 22`, `8:11, 15, 28`, `9:7, 12, 34–35`, `10:1, 20, 27`) | Verified verbatim | PASS |
| Contraction Register | Curly `’` only in conversational human dialogue (`16` verses); divine speeches, prayers, narrative, genealogies, covenant formulas uncontracted | Verified verbatim | PASS |

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| EXO 1:16 | birthing stool | הָאָבְנָיִם | birthstones / potter’s wheel | Dual noun (`אֹבֶן`, H70) describing the two stones/stools supporting a woman in labor; also echoes potter imagery elsewhere (Jer 18:3). |
| EXO 2:3 | papyrus basket | תֵּבַת גֹּמֶא | ark of reeds | Hebrew uses `תֵּבָה` (H8392), the exact word for Noah’s ark (Gen 6–9), framing Moses’s rescue as a new deliverance through water. |
| EXO 2:22 | resident alien | גֵּר | sojourner / stranger | Legal-social category for a protected non-citizen living in another community; links to Israel’s own sojourn in Egypt and later Torah care laws. |
| EXO 3:14 | I AM WHO I AM | אֶהְיֶה אֲשֶׁר אֶהְיֶה | I WILL BE WHO I WILL BE | Hebrew Yiqtol spans ongoing and prospective action; locked to `I AM WHO I AM` per Charter & NT echo (John 8:58), with prospective nuance documented in the note. |
| EXO 5:16 | your own people who are at fault | וְחָטָאת עַמֶּךָ | you are wronging your own people | Ambiguous MT syntax read as 3fs archaic qatal/noun construct (matching `OLV`/`ODV`) vs. 2ms weqatal followed by Swete LXX (`ἀδικήσεις`). |
| EXO 6:12 | faltering speaker | עֲרַל שְׂפָתָיִם | uncircumcised of lips | Concrete covenant metaphor for obstructed/inept speech (repeated in 6:30); `OLV` preserves the literal image while `ODV` conveys the natural English sense. |
| EXO 8:19 | clear separation | פְדֻת | ransoming distinction / deliverance | MT reads `פְּדוּת` (H6304, normally ‘redemption/ransom’), paired with `between my people and your people`; Swete LXX reads `διαστολήν` (‘distinction’). |
| EXO 10:19 | Red Sea | יָמָּה סּוּף | Sea of Reeds | Literally ‘Sea of Reeds’ (Egyptian *ṯwf*, same word as 2:3, 5); `ODV` retains the traditional LXX-derived ‘Red Sea’ aligned with Exod 23:31 and the verse note. |

---

## Note-vs.-ODV Flags

None. All `exegetical_note` entries referencing `ODV` wording (`3:2`, `3:9`, `3:14`, `5:4`, `5:16`, `6:3`, `6:8`, `6:12`, `6:30`, `7:3`, `7:13`, `7:14`, `7:20`, `8:19`, `10:19`) were cross-checked and remain 100% aligned with the polished `dynamic` text.
