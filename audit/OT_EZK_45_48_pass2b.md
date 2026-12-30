# Pass 2B Literary & Clean-Room Audit Report — Ezekiel (`EZK`) Chapters 45–48 (FINAL Ezekiel Audit Batch)

- **Scope:** `EZK 45–48` (`4` chapters, `107` prose verses, `1,669` WLC/OSHB tokens)
- **Files Audited (edited in place, `"auditor_model": ""` preserved):**
  - `json/ot/EZK/ch_45.json` (`7` field-level edits across `7` verses)
  - `json/ot/EZK/ch_46.json` (`7` field-level edits across `6` verses)
  - `json/ot/EZK/ch_47.json` (`25` field-level edits across `14` verses)
  - `json/ot/EZK/ch_48.json` (`5` field-level edits across `3` verses)
- **Total Field-Level Surgical Edits Applied:** **`44`** across `30` verses (`43` main-tier edits + `1` `exegetical_note` hygiene edit at `48:35`)
- **Prior Pass 2A Report Preserved:** `audit/OT_EZK_45_48_pass2a.md` (**`13/13`** Pass 2A `exegetical_note` edits verified intact verbatim)
- **Governance:** `CHARTER.md` (v2.0) & `data\ot\EZK\brief_EZK.md`

---

## 1. Quantitative, Architectural & Lock Verification Summary

| Gate / Lock | Required | Verified Result | Status |
|---|---|---|---|
| Chapters / Verses / Prose | `4` ch / `107` prose vv / `0` poetry / `0` `\n` | `4` ch / `107` prose vv / `0` poetry / `0` `\n` | PASS |
| `YHWH` / `Yahweh` Totals | `22 / 22 / 22` (`13` `H3068` + `9` `H3069`) | `OAV: 22`, `OLV: 22`, `ODV: 22` | PASS |
| `H3069` Compound Locks | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | `9 / 9 / 9` exact; `0` all-caps `LORD` / `0` `Lord GOD` | PASS |
| `47:6` `בֶּן־אָדָם` | `son of man` (`OAV`/`OLV`) / `mortal` (`ODV`) | `1 / 1 / 1` exact (93rd and final vocative in `EZK`) | PASS |
| `EZK 40–48` `court` / `courtyard` Lock | `OLV`: `court`, `ODV`: `courtyard` | `0` stray `court`/`courts` in `ODV` (fixed `46:21, 22, 23`!) | PASS |
| `EZK 42–46` `holy chambers` / `sacred chambers` | `OLV`: `holy chambers`, `ODV`: `sacred chambers` | `46:19` matches `42:13` & `44:19` | PASS |
| `EZK 41–46` `doorpost` Lock | Harmonize `מְזוּזַת` (`41:21, 43:8, 45:19, 46:2`) | `46:2` `ODV` harmonized `gatepost` → `doorpost` | PASS |
| Whole-OT `ODV` `fellowship offerings` Lock | Match `LEV` (`25/25`), `NUM` (`3/3`), `DEU` (`1/1`), `EZK 43:27` | `0` stray `peace offerings` in `ODV` (fixed `45:15, 17; 46:2, 12 [×2]`!) | PASS |
| Formal `OLV` `wadi` (`נַחֲלָה`) | Keep `Wadi of Egypt` in `ODV`/notes, formal `wadi` in `OLV` | Harmonized `47:19` & `48:28` `OLV` | PASS |
| Masoretic *Ketiv/Qere* | `14v / 14p` (incl. `48:16` KwQ) | `EZK` total `99/99` (`134` pairs) verified clean | PASS |
| Pass 2A Apparatus Edits | Preserve all `13/13` verbatim | **`13 / 13` verified intact verbatim** | PASS |
| Register & Hygiene | `0` `shall`/`behold`/`lest`/`exceedingly`/contractions/archaisms in `OLV`/`ODV`, `0` `foursquare` in `ODV`, `0` single `[...]` in `OLV`/`ODV`, `0` ASCII quotes, `0` `*`/`_`, `0` doubled words, `0` bare `OXIA`, balanced curly quotes | All PASS (`ch 45: 9/9`, `ch 46: 12/12`, `ch 47: 9/9`, `ch 48: 6/6`; `note` parens `114/114, 84/84, 89/89, 94/94`; `0` stray `shall` even in `exegetical_note` after `48:35` fix!) | PASS |
| `word_ratio` Bounds | `[0.85, 4.20]` across all `321` tier-verses | `0` out-of-range flags | PASS |
| `auditor_model` | Keep `""` on all 4 chapters | `""` on `ch_45..48.json` | PASS |

---

## 2. Itemized Surgical Edits Applied (`44` Field-Level Edits Across `30` Verses)

### A. Ezekiel 45 (`ch_45.json` — `7` Edits)

| # | Ref | Tier | Category | Before | After |
|---:|---|---|---|---|---|
| 1 | `45:1` | `OLV` | Clean-room de-echo (ESV) | `“When you allot the land as an inheritance, you will set apart a sacred contribution to Yahweh, a holy portion from the land: its length will be twenty-five thousand cubits and its width ten thousand cubits. It will be holy throughout all its territory all around.` | `“When you apportion the land as an inheritance, you will reserve for Yahweh a contribution, a holy portion of the land: twenty-five thousand cubits long and ten thousand cubits wide. Its entire expanse, border to border, will be holy.` |
| 2 | `45:2` | `OLV` | Clean-room de-echo (ESV) | `Of this, the sanctuary enclosure will be five hundred by five hundred cubits, square on all sides, with fifty cubits of open space around it.` | `Of this, the sanctuary compound will be five hundred by five hundred cubits, squared on every side, bordered by fifty cubits of open margin.` |
| 3 | `45:8` | `OLV` | Clean-room de-echo (ESV) | `This land will be his possession in Israel. Then my princes will no longer oppress my people, but will let the house of Israel hold the land according to their tribes.”` | `This land will belong to him as his holding in Israel; never again will my princes oppress my people, but they will yield the land to the house of Israel tribe by tribe.”` |
| 4 | `45:9` | `OLV` | Clean-room de-echo (ESV/NRSV) | `Thus says the Lord Yahweh: “Enough, you princes of Israel! Put away violence and oppression, and practice justice and righteousness. Stop your evictions of my people, declares the Lord Yahweh.` | `Thus says the Lord Yahweh: “Enough of this, princes of Israel! Cast aside violence and ruin; uphold justice and righteousness. Lift your evictions off my people, declares the Lord Yahweh.` |
| 5 | `45:10` | `OLV` | Clean-room de-echo (BSB/ESV) | `You must have honest scales, an honest ephah, and an honest bath.` | `Keep honest balance scales, an honest ephah, and an honest bath.` |
| 6 | `45:15` | `ODV` | Offering lock (`LEV`/`NUM`/`DEU`/`EZK 43:27`) | `…and peace offerings to make atonement for the people…` | `…and fellowship offerings to make atonement for the people…` |
| 7 | `45:17` | `ODV` | Offering lock (`LEV`/`NUM`/`DEU`/`EZK 43:27`) | `…and peace offerings to make atonement for the house of Israel.”` | `…and fellowship offerings to make atonement for the house of Israel.”` |

### B. Ezekiel 46 (`ch_46.json` — `7` Edits)

| # | Ref | Tier | Category | Before | After |
|---:|---|---|---|---|---|
| 8 | `46:2` | `OLV` | Clean-room de-echo (ESV) & cadence | `The prince will enter from outside by way of the vestibule of the gate and stand by the doorpost of the gate, while the priests offer his burnt offering and his peace offerings. He will bow in worship at the threshold of the gate and then go out, but the gate must not be shut until evening.` | `Entering from outside through the gate’s vestibule, the prince will stand beside its doorpost while the priests offer his burnt offering and his peace offerings. He will bow in worship at the threshold of the gate and then depart, though the gate will remain open until evening.` |
| 9 | `46:2` | `ODV` | `doorpost` lock (`45:19`) + `fellowship offerings` lock | `…stand beside the gatepost while the priests offer his burnt offering and peace offerings… but the gate must remain open until evening.` | `…stand beside the doorpost while the priests offer his burnt offering and fellowship offerings… while the gate stays open until evening.` |
| 10 | `46:9` | `OLV` | Clean-room de-echo (ESV) | `When the people of the land come before Yahweh at the appointed festivals, whoever enters by way of the north gate to worship must go out by way of the south gate, and whoever enters by way of the south gate must go out by way of the north gate. No one may turn back through the gate by which he entered; each must go out straight ahead.` | `When the people of the land come before Yahweh at the appointed festivals, anyone entering through the north gate to worship must exit through the south gate, and anyone entering through the south gate must exit through the north gate. No one may turn back through the gate of entry; each must pass straight out opposite it.` |
| 11 | `46:12` | `ODV` | Offering lock (`×2` `peace` → `fellowship`) | `…whether a burnt offering or peace offerings… his burnt offering and peace offerings…` | `…whether a burnt offering or fellowship offerings… his burnt offering and fellowship offerings…` |
| 12 | `46:21` | `ODV` | Architectural lock (`courtyard`) | `…a smaller enclosed court.` | `…a smaller enclosed courtyard.` |
| 13 | `46:22` | `ODV` | Architectural lock (`courtyard`) | `…were enclosed courts, each measuring…` | `…were enclosed courtyards, each measuring…` |
| 14 | `46:23` | `ODV` | Architectural lock (`courtyard`) | `…each of the four courts was a stone ledge…` | `…each of the four courtyards was a stone ledge…` |

### C. Ezekiel 47 (`ch_47.json` — `25` Edits: Full `47:1–12` River of Life Clean-Room Pass + `47:19, 22`)

| # | Ref | Tier | Category | Before | After |
|---:|---|---|---|---|---|
| 15 | `47:1` | `OLV` | Heavy de-echo (CSB/ESV/NIV) | `Then he brought me back to the entrance of the temple, and there was water flowing out from beneath the threshold of the temple toward the east, for the temple faced east; and the water was flowing down from beneath the south side of the temple, south of the altar.` | `Then he led me back to the doorway of the temple, and there water emerged from under its threshold, heading eastward—for the temple front faced east. From beneath the temple’s south flank, just south of the altar, the water poured down.` |
| 16 | `47:1` | `ODV` | De-echo (NIV/CSB) | `Then the man brought me back to the entrance of the temple, and I saw water flowing out from beneath the temple threshold toward the east, since the temple faced east. The water was running down from beneath the south side of the temple, just south of the altar.` | `Then the man led me back to the temple doorway, where I saw water streaming eastward from underneath the threshold, because the front of the temple faced east. The water ran down from under the southern flank of the temple, south of the altar.` |
| 17 | `47:2` | `OLV` | Heavy de-echo (ESV) | `Then he brought me out by way of the north gate and led me around on the outside to the outer gate facing east; and there water was trickling out on the south side.` | `He then escorted me out through the north gate and circled me along the exterior wall to the outer eastern gate; there, along its southern flank, a stream came trickling forth.` |
| 18 | `47:2` | `ODV` | De-echo (NIV/NLT) | `Then he led me out through the north gate and took me around the outside to the outer east gate, and there I saw the water trickling out on the south side.` | `Next he guided me out by the north gate and circled around outside to the outer east gate, where I saw a small stream trickling along the south flank.` |
| 19 | `47:3` | `OLV` | Heavy de-echo (ESV/NIV) | `As the man went eastward with a measuring line in his hand, he measured off a thousand cubits and led me through the water; it was ankle-deep.` | `Stepping eastward with a measuring cord in his hand, the man paced off a thousand cubits and brought me across the stream; the water reached to the ankles.` |
| 20 | `47:3` | `ODV` | De-echo (NIV/CSB) | `Going eastward with a measuring line in his hand, the man measured off a thousand cubits and had me wade across the water; it came up to my ankles.` | `The man walked east holding a measuring cord. After marking off a thousand cubits, he had me wade across; the water only reached my ankles.` |
| 21 | `47:4` | `OLV` | Heavy de-echo (ESV/NIV) | `He measured off another thousand and led me through the water, and it was knee-deep. He measured off another thousand and led me through, and the water was waist-deep.` | `Another thousand cubits he marked off, and brought me across; now the water rose to the knees. Yet another thousand he marked off, and brought me across; now it climbed to the waist.` |
| 22 | `47:4` | `ODV` | De-echo (NIV/CSB) | `He measured off another thousand cubits and led me across the water, and it reached my knees. He measured off another thousand and led me across again, and it rose to my waist.` | `He marked off a second thousand cubits and had me wade through again—now the water reached my knees. After a third thousand, he took me across once more, and the water climbed to my waist.` |
| 23 | `47:5` | `OLV` | Heavy de-echo (ESV/NIV) | `He measured off another thousand, and it was a river I could not cross, for the water had risen—water deep enough to swim in, a river that could not be crossed.` | `When he marked off another thousand, it had become a torrent I could not ford, for the waters had swelled—depths fit for swimming, a torrent no one could cross.` |
| 24 | `47:5` | `ODV` | De-echo (NIV) | `He measured off another thousand cubits, and by now it was a river too deep to cross; the water had risen high enough to swim in—a surging river that no one could wade across.` | `After he marked off another thousand cubits, it had turned into a river I could no longer ford. The water had swelled deep enough for swimming—a wide, surging torrent too deep to wade across.` |
| 25 | `47:6` | `OLV` | De-echo (ESV/NIV) | `…Then he led me back along the bank of the river.` | `…Then he guided me back along the river’s edge.` |
| 26 | `47:6` | `ODV` | De-echo (ESV/NIV) | `…Then he led me back along the bank of the river.` | `…Then he brought me back along the riverbank.` |
| 27 | `47:7` | `OLV` | De-echo (ESV) | `As I returned, I saw on the bank of the river a great multitude of trees on both sides.` | `On my return, I saw along the riverbank abundant trees on this side and on that.` |
| 28 | `47:8` | `OLV` | Heavy de-echo (ESV) | `He said to me, “This water flows toward the eastern region, goes down into the Arabah, and enters the sea; when it empties into the stagnant sea, its waters will be healed.` | `He told me, “These waters stream toward the eastern district, descend through the Arabah, and reach the sea; once they spill into the stagnant sea, its waters will be healed.` |
| 29 | `47:8` | `ODV` | Tighten (`east…eastern` tautology) | `He told me, “This water flows east into the eastern region, descends into the Arabah valley, and empties into the Dead Sea. As soon as it pours into those stagnant waters, the sea becomes fresh and healed.` | `He explained, “This stream travels toward the eastern territory, drops down into the Arabah valley, and pours into the Dead Sea. As soon as it mixes with those stagnant waters, the sea itself is healed and turns fresh.` |
| 30 | `47:9` | `OLV` | Heavy de-echo (ESV) | `And wherever the river goes, every living creature that swarms will live; there will be very many fish, because these waters flow there and the sea is healed, so everything will live wherever the river flows.` | `Wherever the rushing stream arrives, every teeming creature will thrive, and fish will abound in vast numbers. Because these waters reach it, the sea’s waters are healed; and life will flourish wherever the river makes its way.` |
| 31 | `47:9` | `ODV` | De-echo & cadence | `Wherever this river flows, swarms of living creatures will thrive. There will be abundant fish, because wherever this water reaches, the salty waters are healed; everything will come to life wherever the river goes.` | `Wherever this torrent reaches, swarms of living creatures will thrive, and fish will multiply in huge numbers. Because this stream enters the sea, the salty water is healed; every living thing thrives wherever the river flows.` |
| 32 | `47:10` | `OLV` | De-echo (ESV) + remove `exceedingly` | `Fishermen will stand beside it from En-gedi to En-eglaim; it will be a place for spreading nets. Its fish will be of every kind, like the fish of the Great Sea, exceedingly plentiful.` | `From En-gedi to En-eglaim, fishermen will stand along its shore, where nets will be spread out. Its fish will be as varied in kind as those of the Great Sea, teeming in abundance.` |
| 33 | `47:10` | `ODV` | De-echo & cadence | `Fishermen will stand along its shore from En-gedi all the way to En-eglaim, and the shoreline will be a place for spreading fishing nets. The sea will teem with every kind of fish, just like the Mediterranean Sea.` | `From En-gedi all the way to En-eglaim, fishermen will line its shore, spreading their nets along the coast. Every kind of fish will fill those waters, just as abundant as in the Mediterranean.` |
| 34 | `47:11` | `OLV` | De-echo (ESV/NIV) | `Yet its swamps and marshes will not be healed; they will be left for salt.` | `Its swamps and marshes, however, will remain unhealed, given over to salt.` |
| 35 | `47:11` | `ODV` | Register polish | `However, its swamps and marshes will not become fresh; they will be left behind to supply salt.` | `Its swamps and marshes, though, will stay salty and unhealed, reserved as a source of salt.` |
| 36 | `47:12` | `OLV` | Heavy de-echo (ESV) | `Along both banks of the river, on this side and on that, every kind of fruit tree will grow. Their leaves will not wither, nor will their fruit fail; every month they will bear fresh fruit, because the water for them flows from the sanctuary. Their fruit will be for food, and their leaves for healing.”` | `Beside the river, on this bank and on that, every food-bearing tree will rise. Their foliage will never wither and their crop will never give out; month after month they will yield new fruit, since the waters feeding them stream straight from the sanctuary. Their fruit will furnish food, and their leaves will serve for healing.”` |
| 37 | `47:12` | `ODV` | Heavy de-echo (NIV/CSB/BSB) | `All kinds of fruit trees will grow along both banks of the river. Their leaves will never wither and their fruit will never fail; they will produce a fresh crop every single month, because the water nourishing them flows straight from the sanctuary. Their fruit will serve as food, and their leaves will bring healing.”` | `Every kind of fruit tree will line both sides of the river. Their leaves will never shrivel, and their harvest will never run dry. Every month they will ripen a new crop, because the stream feeding them comes straight out of the sanctuary. Their fruit will provide nourishment, and their leaves will bring healing.”` |
| 38 | `47:19` | `OLV` | Formal MT fidelity (`נַחֲלָה`) | `…and along the Wadi of Egypt to the Great Sea.` | `…and along the wadi to the Great Sea.` |
| 39 | `47:22` | `OLV` | De-echo (ESV) | `…along with you they will be allotted an inheritance among the tribes of Israel.` | `…with you they will share an allotted inheritance among the tribes of Israel.` |

### D. Ezekiel 48 (`ch_48.json` — `5` Edits)

| # | Ref | Tier | Category | Before | After |
|---:|---|---|---|---|---|
| 40 | `48:20` | `ODV` | Register (remove archaic `foursquare`) | `…set apart this foursquare tract combining the sacred district and the city property.` | `…set apart this square tract combining the sacred district and the city property.` |
| 41 | `48:28` | `OLV` | Formal MT fidelity (`נַחֲלָה`, match `47:19`) | `…and along the Wadi of Egypt to the Great Sea.` | `…and along the wadi to the Great Sea.` |
| 42 | `48:35` | `OLV` | Clean-room de-echo (ESV/NASB) | `The circumference of the city will be eighteen thousand cubits. And the name of the city from that day on will be: “Yahweh Is There.”` | `All around, its circuit will measure eighteen thousand cubits; and from that day onward, the city will bear this name: “Yahweh Is There.”` |
| 43 | `48:35` | `ODV` | Clean-room de-echo & cadence | `The perimeter of the city will measure eighteen thousand cubits all the way around. And from that day forward, the name of the city will be: “Yahweh Is There.”` | `All the way around, the city’s outer edge will measure eighteen thousand cubits. From that day forward, it will carry one name: “Yahweh Is There.”` |
| 44 | `48:35` | `note` | Hygiene (stray `shall` in Swete LXX gloss) | `…from the day it comes into being, shall be its name’` | `…from the day it comes into being, will be its name’` |

---

## 3. Post-Edit Validator Outputs

### `python pipeline\verify_major_prophets.py EZK`
```text
=== EZK VERIFICATION ===
Chapters: 48 | Verses: 1273 | auditor_model: 44/48
Divine Name tokens: H3068=217, H3069=217, H3050=0 | OAV YHWH=434, OLV Yahweh=434, ODV Yahweh=434
Poetry: 110 | Sheol: 5/5 | K/Q noted: 99/99 (134 pairs)
Errors (4):
  [ERR] EZK 45: missing auditor_model
  [ERR] EZK 46: missing auditor_model
  [ERR] EZK 47: missing auditor_model
  [ERR] EZK 48: missing auditor_model
```
*(ONLY the `4` expected `missing auditor_model` notices; `0` other errors or warnings across all 48 chapters of Ezekiel!)*

### `export_bible.audit_ot_chapter("EZK", ch, src, tr)`
```text
EZK 45: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0, dq_oav=3/3, dq_olv=3/3, dq_odv=3/3
EZK 46: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0, dq_oav=4/4, dq_olv=4/4, dq_odv=4/4
EZK 47: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0, dq_oav=3/3, dq_olv=3/3, dq_odv=3/3
EZK 48: errs=[], warns=[], auditor_model='', non_nfc=0, bare_oxia=0, dq_oav=2/2, dq_olv=2/2, dq_odv=2/2
```

**Verdict:** `EZK 45–48` (and the entire **48-chapter, 1,273-verse Book of Ezekiel**) passes **Pass 2B Literary & Clean-Room Audit** cleanly! Ready for final coordinator review and `auditor_model` stamping (kept `""` here per instructions).
