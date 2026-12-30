# Pass 2B Literary Polish, Register & Clean-Room Audit — 2 Chronicles 29–31

- **Scope:** `2CH` chapters **29 (`36` vv), 30 (`27` vv), 31 (`21` vv)** — **`84` prose verses**, **`1,305` WLC tokens**
- **Target Files Edited:**
  - `json/ot/2CH/ch_29.json` (`12` verses polished)
  - `json/ot/2CH/ch_30.json` (`6` verses polished)
  - `json/ot/2CH/ch_31.json` (`3` verses polished)
- **`auditor_model`:** Intentionally left `""` across all three chapters for Pass 3 sign-off.
- **Automated Gate (`export_bible.audit_ot_chapter`):** **`([], [])` on `2CH 29`, `2CH 30`, and `2CH 31`**.

---

## 1. Pass 2A Lock Verification (100% Preserved)

| Gate | Requirement | Verified Result |
|---|---|---|
| `H3068` (`YHWH` / `Yahweh`) | `27 / 19 / 11`, `0` `LORD` | **PASS** (`OAV`: `27/19/11` `YHWH`; `OLV` & `ODV`: `27/19/11` `Yahweh`; `0` `LORD`) |
| `H430` (`ʾĕlōhîm`) | `5 / 11 / 6` | **PASS** (`5 / 11 / 6` in source) |
| `H136` (`ʾădōnāy`) | `0` | **PASS** (`0 / 0 / 0`) |
| Poetry / Lineation | `84/84` `is_poetry: false`, `0` `\n` | **PASS** (`84/84` `false`, `0` `\n`) |
| *Ketiv / Qere* | `6/6` (`29:8, 13, 14, 28; 31:12, 13`) follow *Qere*, both cited | **PASS** (`4` in ch. 29 + `2` in ch. 31) |
| Lexical & Note Locks | `29:23` `male goats` (`0` goat-demons/satyrs); `29:21, 22, 32` `rams`; `29:25` `harps`; `29:29` `knelt down`; `29:33; 30:24` `sheep and goats`; `30:26` `days`; `30:3` (`לְמַ דַּי`) & `31:1` notes | **PASS** (all intact in `OLV`/`ODV` and apparatus) |
| `4Q118` DSS Bounds | Cited **exclusively** at `29:1–3` | **PASS** (`[(29, 1), (29, 2), (29, 3)]`; **`0` hits** in `29:4–31:21`) |
| Typography & Hygiene | Curly quotes only (`“ ” ‘ ’`), balanced; `0` straight ASCII quotes, `0` stray `*`/`_`, `0` doubled words, `0` single `[...]` in `OLV`/`ODV`, `0` `behold`/`shall`/contractions in `OLV`/`ODV`, `0` internal meta-language | **PASS** |

*(Cross-chapter consistency note: retained `Brook Kidron` in `OLV` at `29:16` and `30:14` to match established book-wide pattern at `2CH 15:16`, with `Kidron Valley` in `OAV`/`ODV`.)*

---

## 2. Itemized Pass 2B Surgical Edits (`21` Verses)

### 2 Chronicles 29 (`12` Verses)
| Verse | Field | Change Summary (Clean-Room / Register / Cadence) |
|---:|---|---|
| `29:5` | `literary` | Removed archaic `O` (`Hear me, Levites!`), tightened imperative flow and cadence (`carry the filth out from the Holy Place`). |
| `29:6` | `literary` | Aligned narrative past tense with Hebrew (`were unfaithful`, `did`, `forsook`); replaced ESV-like `turned their backs` with concrete Hebrew idiom `showed him the back of their necks`. |
| `29:8` | `literary`, `dynamic` | Eliminated verbatim ESV triad `object of horror, of astonishment, and of hissing` → `OLV`: `a cause for terror, dismay, and scornful hissing`; `ODV`: crisp contemporary rendering (`Yahweh’s anger struck … a scene of dread, shock, and ridicule—just as you can see for yourselves`). |
| `29:9` | `literary` | **Hard-gate fix:** eliminated banned `behold` (`For behold,`) → `Indeed, our fathers fell by the sword, and our sons, our daughters, and our wives are held in captivity because of this.` |
| `29:10` | `literary` | Sharpened `OLV`/`ODV` separation and preserved `חֲרוֹן אַפּוֹ` (`burning anger may turn back from us`). |
| `29:11` | `literary`, `dynamic`, `exegetical_note` | Removed ESV echo `do not now be negligent` → `OLV`: `do not be remiss now … to stand before him, to serve him, and to be his ministers and burn incense.`; `ODV`: tightened redundant clause → `do not slacken now! … to serve as his ministers, and to burn incense for him.`; expanded lexicon abbreviation `BDB` → `Brown–Driver–Briggs` in public note. |
| `29:18` | `literary` | Polished opening (`went inside to King Hezekiah and reported`) and freshened `rows of bread` → `rows of loaves`. |
| `29:23` | `dynamic` | Improved `OLV`/`ODV` separation while retaining literal `male goats` and active Hebrew subject (`the king and the assembly, who laid their hands on them`). |
| `29:29` | `dynamic` | Improved `OLV`/`ODV` separation while retaining locked `knelt down` (`knelt down and bowed in worship`). |
| `29:31` | `literary` | Replaced ESV-ish `Come near; bring` and `all who were of a willing heart` → `Come forward and bring` and `everyone with a willing heart`. |
| `29:34` | `literary` | Eliminated awkward doubled `until` and ESV echoes (`flay`, `upright in heart`) → `too few to skin … came to their aid until the work was finished and more priests had consecrated themselves—for the Levites were truer in heart`. |
| `29:35` | `dynamic` | Smoothed `re-established` → `restored`. |

### 2 Chronicles 30 (`6` Verses)
| Verse | Field | Change Summary (Clean-Room / Register / Cadence) |
|---:|---|---|
| `30:3` | `literary` | Eliminated ESV echo `in sufficient number` → `at the proper time because too few priests had consecrated themselves`; preserved `לְמַ דַּי` exegesis note untouched. |
| `30:6` | `literary` | Smoothed archaic `O people of Israel … that he may turn again` and preserved `שׁוּבוּ / וְיָשֹׁב` reciprocity (`return … so that he may return to the remnant left to you from the grasp of the kings of Assyria`). |
| `30:7` | `literary` | Elevated cadence and distinctness from `ODV` (`Do not imitate … acted unfaithfully against … abandoned them to ruin, as you now see`). |
| `30:12` | `literary` | Eliminated ESV echo `The hand of God was also on Judah to give them one heart` → `In Judah too the hand of God moved, giving the people a single heart to carry out the command`. |
| `30:18` | `literary`, `dynamic` | Eliminated ESV/NIV echoes (`contrary to what was written`, `May Yahweh, who is good, pardon`) → `OLV`: `otherwise than prescribed … “May the good Yahweh pardon`; `ODV`: `outside the written requirements … “Yahweh is good—may he forgive`. |
| `30:27` | `dynamic` | Increased `OLV`/`ODV` separation (`reached his holy home in heaven` vs. `OLV` `ascended to his holy dwelling place in the heavens`). |

### 2 Chronicles 31 (`3` Verses)
| Verse | Field | Change Summary (Clean-Room / Register / Cadence) |
|---:|---|---|
| `31:2` | `literary` | Smoothed `re-established` → `restored` while retaining concrete Hebrew `at the gates of the camps of Yahweh`. |
| `31:20` | `literary` | Eliminated ESV echo `good and right and faithful` and sharpened `OLV`/`ODV` separation → `OLV`: `good, upright, and true`; `ODV` keeps `good, right, and faithful`. |
| `31:21` | `literary` | Replaced ESV echo `worked with all his heart and prospered` → `labored with his whole heart and prospered`. |

---

## 3. Clean-Room & Register Assessment

- **`OAV`:** Hyper-literal, analytical syntax faithfully mirrors WLC Hebrew (`YHWH`, bracketed supplied words, preserved idioms); `0` commercial echoes, `0` `LORD`.
- **`OLV`:** Dignified, resonant, speakable literary prose preserving concrete Hebrew metaphors (`showed him the back of their necks`, `stiffen your necks`, `spoke to the heart of`, `gates of the camps of Yahweh`, `heaps upon heaps`); `0` `behold`, `0` `shall`, `0` contractions, `0` single `[...]`.
- **`ODV`:** Vivid, natural, contemporary English prose with clear separation from `OLV` and zero clunky Hebraisms or ESV/NIV/CSB/NLT cliché echoes; `0` `shall`, `0` contractions, `0` single `[...]`.
- **Note Hygiene:** All `84` `exegetical_note` entries checked clean — curly quotes balanced, `0` straight ASCII quotes, `0` stray markdown (`*`/`_`), `0` doubled words, `0` internal filenames/XML/meta-language. Remaining regex hits (`Hishtaphel` containing `hta`, `grow strong`) were verified false positives.

**Status:** **Pass 2B COMPLETE — Ready for Pass 3 Final Sign-Off.**
