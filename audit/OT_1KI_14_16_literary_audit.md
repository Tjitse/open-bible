# Pass 2B Literary, Register & Clean-Room Audit — 1 Kings (`1KI`) Chapters 14–16

- **Scope:** `1KI 14–16` (`99` prose verses: ch. 14 = `31`, ch. 15 = `34`, ch. 16 = `34`)
- **Governance:** `CHARTER.md` v2.0 • `data/ot/1KI/brief_1KI.md` • `data/ot/glossary_historical.json`
- **Status:** **29 surgical `OLV` edits applied** (`ch_14`: `8`, `ch_15`: `8`, `ch_16`: `13`). `OAV` and `ODV` untouched (already concordant / clean contemporary English).
- **Mandatory Audit Gate (`export_bible.audit_ot_chapter`):** `14 ([], [])` • `15 ([], [])` • `16 ([], [])` (`0` errors, `0` warnings)
- **`auditor_model`:** `""` (left blank for Pass 3 final stamp)

---

## 1. Hard-Lock & Hygiene Verification Matrix

| Gate | Requirement | Verified Result |
|---|---|---|
| `H3068` (`35×`: `13, 11, 11`) | `OAV` `YHWH` / `OLV` & `ODV` `Yahweh` / `0` all-caps `LORD` | **PASS** (`35/35`, `0` `LORD`) |
| `OLV` register | `0` `behold`, `0` contractions, `0` single `[...]`, elevated rhythmic prose | **PASS** (`5` `behold` removed: `14:5, 10, 19; 15:19; 16:3`) |
| `ODV` register | `0` `shall`, `0` `behold`, `0` contractions, `0` single `[...]` | **PASS** (`0` violations) |
| Typography & quotes | `0` ASCII quotes, `100%` balanced curly quotes (tiers & notes), `0` stray `*`/`_`, `0` doubled words | **PASS** |
| Pass 2A locks | `14:5` jussive/future; `14:10` harmonized w/ `1KI 21:21`/`2KI 9:8`; `14:15` `as`/`just as` + `Asherah poles`; `14:17` `the boy died`; `15:18` `King Asa` (*Qere*); `15:20` `struck`; `16:9` `the chariotry` | **PASS** (`15:20` `OLV` aligned `conquered` → `struck`!) |
| `K/Q` (`7/7`) | `14:2, 25; 15:15, 18; 16:19, 26, 34` follow *Qere*, cite `Ketiv` + `Qere` in note | **PASS** (`7/7`) |
| Prose & DSS bounds | `99/99` `is_poetry: false`, `0` `\n`, `0` DSS citations | **PASS** |
| Public note hygiene | `0` internal filenames, `0` raw JSON/XML/OSHB tags | **PASS** |

---

## 2. Itemized Surgical Edits (`OLV` Only — `29` Verses)

### Chapter 14 (`8` edits)
| Ref | Change | Rationale |
|---|---|---|
| `14:2` | `Arise, I pray you, ... so that none may know ... Look, Ahijah ... he who spoke` → `Rise now ... so that no one will know ... See, Ahijah ... the one who spoke` | Removed archaic KJVism `I pray you`; smoothed speech cadence |
| `14:5` | `And Yahweh had said to Ahijah, “Behold, ...` → `Now Yahweh had said to Ahijah, “See—...` | Eliminated `behold` in `OLV`; preserved `And it shall be, when she comes...` Pass 2A lock |
| `14:10` | `therefore, behold, I am bringing calamity...` → `therefore, see—I am bringing calamity...` | Eliminated `behold` in `OLV`; preserved harmonized `every male, both bond and free in Israel` lock |
| `14:16` | `which he sinned and made Israel to sin.` → `which he committed and by which he caused Israel to sin.` | Replaced archaic `made Israel to sin` with crisp rhythmic syntax |
| `14:19` | `Now the rest of the acts of Jeroboam, how he warred and how he reigned, behold, they are written...` → `The remaining acts of Jeroboam—how he warred and how he reigned—indeed, they are written...` | Eliminated `behold` and broke KJV closing formula while preserving presentative `הִנָּם` contrast with `14:29` |
| `14:22` | `what was evil in the sight of Yahweh, and they provoked him to jealousy with their sins that they committed,` → `evil in the eyes of Yahweh, provoking him to jealousy through the sins they committed—` | Concrete Hebrew metaphor `in the eyes of Yahweh` (breaking ESV/NIV `in the sight of` and matching `15:5, 11`) |
| `14:23` | `they also built for themselves high places and sacred pillars and Asherah poles on every high hill and under every green tree.` → `they too built for themselves high places, sacred pillars, and Asherah poles on every high hill and beneath every lush green tree.` | Broke KJV/ESV `under every green tree` with `רַעֲנָן` (`lush green`) |
| `14:29` | `Now the rest of the acts of Rehoboam` → `As for the remaining acts of Rehoboam` | Broke rote KJV/ESV closing archival cadence (aligned across `ch 14–16`) |

### Chapter 15 (`8` edits)
| Ref | Change | Rationale |
|---|---|---|
| `15:7` | `The rest of the acts of Abijam` → `As for the remaining acts of Abijam` | Consistent clean-room `OLV` archival formula |
| `15:19` | `Behold, I am sending to you a present of silver and gold. Go, break ... that he may withdraw` → `See, I have sent you a gift of silver and gold. Go, break ... so that he may withdraw` | Eliminated `behold`, aligned Qatal `שָׁלַחְתִּי` (`I have sent`), smoothed purpose clause |
| `15:20` | `and conquered Ijon, Dan, Abel-beth-maacah, and all Chinneroth, with all the land of Naphtali.` → `and struck Ijon, Dan, Abel-beth-maacah, and all Chinneroth, along with all the land of Naphtali.` | **Pass 2A lock harmony:** aligned `OLV` with `OAV`/`ODV` `struck` (`וַיַּךְ`, `H5221`) |
| `15:23` | `Now the rest of all the acts of Asa, all his might, and all that he did, and the cities that he built—... But in his old age he was diseased in his feet.` → `As for all the remaining acts of Asa—all his might, everything he did, and the cities he built—... Yet in his old age he suffered disease in his feet.` | Clean-room archival cadence and tighter closing clause |
| `15:26` | `what was evil in the sight of Yahweh ... which he made Israel to sin.` → `evil in the eyes of Yahweh ... by which he caused Israel to sin.` | Consistent `in the eyes of Yahweh` + non-archaic causative |
| `15:30` | `for the sins of Jeroboam that he sinned and that he made Israel to sin, and because of the anger to which he provoked Yahweh,` → `because of the sins of Jeroboam—which he committed and by which he caused Israel to sin—and the provocation by which he angered Yahweh,` | Captures cognate `בְּכַעְסוֹ אֲשֶׁר הִכְעִיס` cleanly without archaic syntax |
| `15:31` | `Now the rest of the acts of Nadab` → `As for the remaining acts of Nadab` | Consistent clean-room `OLV` archival formula |
| `15:34` | `what was evil in the sight of Yahweh ... and in his sin which he made Israel to sin.` → `evil in the eyes of Yahweh ... in the sin by which he caused Israel to sin.` | Consistent `in the eyes of Yahweh` + non-archaic causative |

### Chapter 16 (`13` edits)
| Ref | Change | Rationale |
|---|---|---|
| `16:2` | `Since I exalted you ... and made you ruler ... and you have walked ... and have made my people Israel to sin,` → `Since I raised you ... and appointed you ruler ... yet you walked ... and caused my people Israel to sin,` | Sharpens adversative `וַתֵּלֶךְ` and removes archaic `made ... to sin` |
| `16:3` | `behold, I will utterly sweep away Baasha and his house, and I will make your house like the house of Jeroboam the son of Nebat.` → `now see—I am sweeping Baasha and his house utterly away, and I will make your house like the house of Jeroboam son of Nebat.` | Eliminated `behold`; captures urgent Hiphil participle `הִנְנִי מַבְעִיר` |
| `16:5` | `Now the rest of the acts of Baasha and what he did, and his might,` → `As for the remaining acts of Baasha—what he did and his might—` | Consistent clean-room `OLV` archival formula |
| `16:7` | `by the prophet Jehu the son of Hanani ... in the sight of Yahweh, provoking him to anger with the work of his hands, in being like the house of Jeroboam, and also because` → `through the prophet Jehu son of Hanani ... in the eyes of Yahweh—provoking him to anger with the work of his hands by becoming like the house of Jeroboam—and because` | Concrete `in the eyes of Yahweh` + cleaner subordination |
| `16:13` | `which they sinned and which they made Israel to sin,` → `which they committed and by which they caused Israel to sin,` | Non-archaic rhythmic syntax |
| `16:14` | `Now the rest of the acts of Elah` → `As for the remaining acts of Elah` | Consistent clean-room `OLV` archival formula |
| `16:19` | `that he committed, doing evil in the sight of Yahweh, ... for his sin which he committed, making Israel to sin.` → `that he committed—doing evil in the eyes of Yahweh, ... in his sin that he committed, causing Israel to sin.` | Concrete `in the eyes of Yahweh` + cleaner phrasing on `וּבְחַטָּאתוֹ` |
| `16:20` | `Now the rest of the acts of Zimri, and the conspiracy that he made,` → `As for the remaining acts of Zimri and the conspiracy he forged,` | Consistent formula + vivid verb `forged` |
| `16:25` | `did what was evil in the sight of Yahweh, and did more evil than all who were before him.` → `did evil in the eyes of Yahweh, acting more wickedly than all who came before him.` | Concrete `in the eyes of Yahweh` + fresh cadence breaking ESV/NIV |
| `16:26` | `all the way of Jeroboam the son of Nebat, and in the sin that he made Israel to sin, ... by their worthless idols.` → `the entire way of Jeroboam son of Nebat, and in the sin by which he caused Israel to sin, ... with their worthless idols.` | Tighter rhythm + consistent `with their worthless idols` (`16:13`) |
| `16:27` | `Now the rest of the acts of Omri that he did, and the might that he showed,` → `As for the remaining acts of Omri—all that he did and the might he displayed—` | Consistent clean-room `OLV` archival formula |
| `16:30` | `the son of Omri did evil in the sight of Yahweh, more than all who were before him.` → `son of Omri did evil in the eyes of Yahweh, surpassing all who had come before him.` | Concrete `in the eyes of Yahweh` + sharp crescendo before Ahab’s Baalism |
| `16:31` | `were too small a thing for him, he took as his wife` → `were a light matter to him, he took to wife` | Breaks ESV/NIV `too small a thing`, capturing `קָלַל` (`H7043`) faithfully |

---

## 3. Clean-Room & Register Notes
- Deliberate three-tier register separation across all `9` moral-evaluation clauses (`14:22; 15:5, 11, 26, 34; 16:7, 19, 25, 30`): `OAV` `in [the] eyes of YHWH`, `OLV` `in the eyes of Yahweh` (concrete Hebrew metaphor), `ODV` `in the sight of Yahweh` (natural modern idiom).
- Preserved `14:20`, `14:31`, `15:8`, `15:24`, `16:6`, `16:28` `OLV` `slept with his fathers` (concrete burial euphemism cross-referenced in `14:20` note) vs. `ODV` `rested with his ancestors ... succeeded him as king`.
- Preserved `15:3` and `15:14` `OLV` `wholly true` (explicitly referenced in their `exegetical_note`s).
- Zero remaining `behold` in `OLV`/`ODV`, zero archaic `I pray you` or `made ... to sin` in `OLV`, zero `shall` in `ODV`, zero contractions or single `[...]` in `OLV`/`ODV`.
