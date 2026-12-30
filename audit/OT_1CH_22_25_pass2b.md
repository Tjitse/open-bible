# Pass 2B Literary Polish, Register & Clean-Room Audit — 1 Chronicles (`1CH`) 22–25

**Scope:** `translations/ot/1CH/ch_22.json` (`19` vv), `ch_23.json` (`32` vv), `ch_24.json` (`31` vv), `ch_25.json` (`31` vv) — **`113` prose verses / `1,197` WLC tokens**.  
**Status:** **PASSED — READY FOR PASS 3** (`auditor_model` intentionally left `""` on all 4 files).

---

## 1. Automated Verification Summary

| Chapter | Verses | WLC Tokens | `export_bible.audit_ot_chapter` | `H3068` | `H430` | `H136` | `is_poetry` / `\n` | Short Vv (`<=4` tok) Ratios | `auditor_model` |
|---:|---:|---:|:---:|---:|---:|---:|:---:|:---:|:---:|
| `1CH 22` | `19` | `307` | `([], [])` | `18` | `10` | `0` | `0` / `0` | `0` | `""` |
| `1CH 23` | `32` | `333` | `([], [])` | `10` | `3` | `0` | `0` / `0` | `4` (`1.75–2.75`) | `""` |
| `1CH 24` | `31` | `270` | `([], [])` | `2` | `2` | `0` | `0` / `0` | `5` (`1.75–2.00`) | `""` |
| `1CH 25` | `31` | `287` | `([], [])` | `3` | `3` | `0` | `0` / `0` | `0` | `""` |
| **Total** | **`113`** | **`1,197`** | **`4/4 ([], [])`** | **`33`** | **`18`** | **`0`** | **`0` / `0`** | **`9` (all in `[0.85, 4.20]`)** | **`""`** |

### Hygiene Gates (All 113 Verses & Notes)
- **Zero** `behold` in `OLV`/`ODV` (eliminated `22:9` `OLV`).
- **Zero** `shall` in `OLV`/`ODV` (eliminated all 12 occurrences across `22:1, 8, 9 [3×], 10 [2×]; 23:4 [2×], 5 [2×], 32 [2×]`).
- **Zero** contractions in `OLV`/`ODV`.
- **Zero** single `[...]` in `OLV`/`ODV`.
- **Zero** all-caps `LORD` across all 3 tiers (`OAV` = `YHWH`, `OLV`/`ODV` = `Yahweh` on all `33` `H3068` tokens).
- **Zero** straight ASCII quotes (`'`/`"`), **100%** balanced curly quotes (`“ ” ‘ ’`) across multi-verse quotations (`22:7–16`, `22:18–19`, `23:4–5`, `23:25–26`) and all `113` `exegetical_note` entries.
- **Zero** stray `*`/`_`, **zero** doubled words, **zero** internal filenames/raw XML/OSHB/meta-language, **zero** Qumran/DSS citations.

### Preserved Pass 2A Locks
- **4/4 Masoretic *Ketiv/Qere*:** `22:7` (`בנו`/`בְּנִי`), `23:9` (`שלמות`/`שְׁלוֹמִית`), `24:24` (`שמור`/`שָׁמִיר`), `25:1` (`הנביאים`/`הַנִּבְּאִים`, Yathir Qere) — primary tiers follow *Qere*; both `Ketiv` and `Qere` retained in `exegetical_note`.
- **3/3 pausal `2ms` suffixes (`22:9, 11, 16`):** masculine singular retained in text and notes.
- **Lexical & factual locks intact:** `22:8` bloodshed, `22:9` `שְׁלֹמֹה`↔`שָׁלוֹם` & `מְנוּחָה`/`וַהֲנִחוֹתִי` rest wordplay, `22:12` genuine `אַךְ`, `22:19` `דָּרַשׁ` (*seek/seeking* across all 3 tiers), `23:29` `H4060` (*measure/size*), `25:1, 6` `H5035` (*harps*), `H4256` (*divisions*), and Pass 2A note fixes (`22:3` `H3559` 6× & `מְחַבְּרוֹת`; `24:30` non-Aaronic Kohathite/Merarite summary).

---

## 2. Itemized Surgical Edits (`28` Verses / `32` Tier Lines)

### `1CH 22` (`16` vv / `20` tier lines: `16` `OLV`, `4` `ODV`)
| Ref | Tier | Reason | Summary of Edit |
|---|:---:|---|---|
| `22:1` | `OLV` | `shall` + ESV echo | `"Here shall be..."` → `"This is to be the house of Yahweh God, and this the altar of burnt offering for Israel."` |
| `22:2` | `OLV` | ESV echo (`gather together`) | Tightened to `"assemble the sojourners living in the land of Israel ... shape dressed stone"`. |
| `22:2` | `ODV` | MT fidelity + tautology | Dropped unattested `"all"` (LXX-only `πάντας`); tightened `"quarry dressed stones"` → `"dress stones"`. |
| `22:3` | `OLV` | ESV echo | Refreshed to `"stored up abundant iron for the nails of the gate doors and for the clamps, and bronze too plentiful to be weighed,"`. |
| `22:3` | `ODV` | MT tightening | Dropped extra `"and fittings"`; `"for nails on the gate doors and for clamps"`. |
| `22:4` | `OLV` | Repetitive + ESV echo | `"cedar timber without number, for the Sidonians and the Tyrians brought abundant cedar to David."` |
| `22:4` | `ODV` | Register separation | `"cedar logs beyond counting, because the Sidonians and Tyrians delivered huge loads of cedar to David."` |
| `22:5` | `OLV` | ESV echo | Refreshed to `"For David reflected, “My son Solomon is young and untried, and the house to be built for Yahweh must be grand beyond measure, renowned for fame and splendor across every land. Therefore let me prepare for it.”"` |
| `22:7` | `OLV` | ESV/KJV echo | `"I had it in my heart"` → `"my own heart was set on building a house for the name of Yahweh my God."` |
| `22:8` | `OLV` | `shall` + ESV echo | Refreshed to `"But the word of Yahweh came to me: ‘You have spilled much blood and fought great wars. You will not build a house for my name, because you have poured out so much blood upon the ground before me."` |
| `22:9` | `OLV` | `Behold` + 3× `shall` + ESV echo | Refreshed to `"Yet a son will be born to you who will be a man of rest, and I will grant him rest from every enemy around him. His name will be Solomon, and I will bestow peace and quietness upon Israel in his days."` |
| `22:10` | `OLV` | 2× `shall` | Both `shall` → `will`. |
| `22:12` | `OLV` | ESV echo | Refreshed to `"Only may Yahweh endow you with insight and understanding, and place you in charge over Israel, so that you may keep the law of Yahweh your God."` |
| `22:13` | `OLV` | **Flagged cliché** (`"Fear not; do not be dismayed."`) + ESV echo | Refreshed to `"Then you will prosper, if you are careful to carry out the statutes and judgments that Yahweh commanded Moses concerning Israel. Be strong and take courage; do not fear, and do not lose heart."` |
| `22:14` | `OLV` | Verbatim ESV echo | Refreshed to `"Through much hardship I have gathered for the house of Yahweh a hundred thousand talents of gold and a million talents of silver, along with bronze and iron beyond weighing because of their abundance. Timber and stone also I have prepared, and to these you may add."` |
| `22:15` | `OLV` | ESV echo | Refreshed to `"With you are workers in great number—stonecutters, masons, carpenters, and every artisan skilled in every kind of craft."` |
| `22:16` | `OLV` | ESV echo | Refreshed to `"Gold, silver, bronze, and iron are beyond count. Rise up and set to work, and may Yahweh be with you.”"` |
| `22:18` | `OLV` | ESV echo + MT `לִפְנֵי ... וְלִפְנֵי` | Refreshed to `"“Is Yahweh your God not with you? Has he not granted you rest all around? For he has placed the inhabitants of the land into my hand, and the land lies subdued before Yahweh and before his people."` |
| `22:19` | `OLV` | Verbatim ESV echo | Refreshed to `"Now set your heart and your very being to seek Yahweh your God. Rise up and build the sanctuary of Yahweh God, so that the ark of the covenant of Yahweh and the holy vessels of God may be brought into the house built for the name of Yahweh.”"` |
| `22:19` | `ODV` | Register polish | `"Arise"` → `"Step forward"`, `"the name of Yahweh"` → `"Yahweh’s name"`. |

### `1CH 23` (`5` vv / `5` `OLV` lines)
| Ref | Tier | Reason | Summary of Edit |
|---|:---:|---|---|
| `23:4` | `OLV` | 2× `shall` | `"“Of these,” David declared, “twenty-four thousand are to oversee the work of the house of Yahweh, six thousand are to be officers and judges,"` |
| `23:5` | `OLV` | 2× `shall` | `"four thousand are to be gatekeepers, and four thousand are to offer praise to Yahweh with the instruments that I have made for giving praise.”"` |
| `23:30` | `OLV` | Verbatim ESV echo | `"They were also to stand morning by morning to give thanks and praise to Yahweh, and the same at evening,"` |
| `23:31` | `OLV` | ESV echo | `"and at every presentation of burnt offerings to Yahweh on the Sabbaths, new moons, and appointed festivals, in the prescribed number, continually before Yahweh."` |
| `23:32` | `OLV` | 2× `shall` | `"So they are to keep charge of the tent of meeting and the sanctuary, and to attend their brothers, the sons of Aaron, in the service of the house of Yahweh."` |

### `1CH 24` (`2` vv / `2` `OLV` lines)
| Ref | Tier | Reason | Summary of Edit |
|---|:---:|---|---|
| `24:19` | `OLV` | ESV echo | `"This was their appointed order of service, to enter the house of Yahweh according to the ordinance handed down through Aaron their father, just as Yahweh, the God of Israel, had commanded him."` |
| `24:31` | `OLV` | ESV echo | Reordered to mirror MT: `"They too cast lots alongside their brothers, the sons of Aaron, before King David, Zadok, Ahimelech, and the heads of the ancestral houses of the priests and of the Levites—the chief ancestral house and the youngest brother alike."` |

### `1CH 25` (`5` vv / `5` `OLV` lines)
| Ref | Tier | Reason | Summary of Edit |
|---|:---:|---|---|
| `25:1` | `OLV` | ESV echo | `"David and the commanders of the army also set apart for service the sons of Asaph, Heman, and Jeduthun, who were to prophesy with lyres, harps, and cymbals. The tally of the men assigned to this work was:"` |
| `25:3` | `OLV` | Cadence | `"—six—under the direction of their father Jeduthun, who prophesied with the lyre, giving thanks and praise to Yahweh."` |
| `25:5` | `OLV` | ESV echo + concrete metaphor | `"by the words of God to lift up his horn"` (preserving `לְהָרִים קָרֶן`). |
| `25:6` | `OLV` | ESV echo | `"All these served under their father’s supervision for the song of the house of Yahweh—with cymbals, harps, and lyres—in the ministry of the house of God; and Asaph, Jeduthun, and Heman answered to the king’s direction."` |
| `25:8` | `OLV` | ESV echo | `"They cast lots for their watches of duty, side by side—the small with the great, the skilled teacher with the pupil."` |

---

## 3. Files Touched
- `json/ot/1CH/ch_22.json`
- `json/ot/1CH/ch_23.json`
- `json/ot/1CH/ch_24.json`
- `json/ot/1CH/ch_25.json`
- `audit/OT_1CH_22_25_pass2b.md`
