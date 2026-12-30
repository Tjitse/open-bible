# Pass 2A Exegetical Fidelity & Apparatus Audit — 2 Chronicles (`2CH`) 8–11

- **Scope:** `2CH 8:1–11:23` (`4` chapters, `91` verses, `1,381` WLC/OSHB tokens)
- **Status:** **PASS — Cleared for Pass 2B / Pass 3** (`auditor_model` intentionally left `""` for Pass 3)
- **Files Audited & Surgically Updated:**
  - `translations/ot/2CH/ch_08.json` (`18` vv, `291` tok)
  - `translations/ot/2CH/ch_09.json` (`31` vv, `486` tok)
  - `translations/ot/2CH/ch_10.json` (`19` vv, `311` tok)
  - `translations/ot/2CH/ch_11.json` (`23` vv, `293` tok)

---

## 1. Automated Gate Verification

| Chapter | Verses | Tokens | `H3068` (`YHWH`/`Yahweh`) | `H430` | `H136` | K/Q Pairs | Swete `LXX-B` | `audit_ot_chapter` | `auditor_model` |
|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| **8** | `18` | `291` | `6` | `1` | `0` | `2` (`8:10, 18`) | `18/18` | `([], [])` | `""` |
| **9** | `31` | `486` | `4` | `4` | `0` | `2` (`9:10, 29`) | `31/31` | `([], [])` | `""` |
| **10** | `19` | `311` | `1` | `1` | `0` | `0` | `19/19` | `([], [])` | `""` |
| **11** | `23` | `293` | `6` | `3` | `0` | `1` (`11:18`) | `23/23` | `([], [])` | `""` |
| **Total** | **`91`** | **`1,381`** | **`17`** | **`9`** | **`0`** | **`5`** | **`91/91`** | **ALL `([], [])`** | **ALL `""`** |

- **Locked Poetry Gate:** **`10:16`** verified `is_poetry: true` with exact line counts **`[6, 6, 6]`** across `OAV`/`OLV`/`ODV` (prose intro + 4 poetic cola + closing frame; MT omits `וַיַּרְא` and `דָּבָר` while adding `אִישׁ` [L4] and `כָּל־` [L6]). All remaining **`90` verses** verified `is_poetry: false` with `0` `\n` characters.
- **Formatting & Quote Balance:** Zero all-caps `LORD` in main tiers; zero single `[...]` in `OLV`/`ODV`; zero ASCII straight quotes; `12/12` chapter×tier cross-verse curly-quote spans balanced; zero stray markdown italics in `exegetical_note`; zero `Qumran`/`DSS`/`4Q118` citations (`4Q118` preserves only `2CH 28:27–29:3`).
- **Masoretic Paragraph Starts:** `100%` aligned across all 4 chapters (`ch 8`: `1, 10, 12, 17`; `ch 9`: `1, 13, 17, 22, 25`; `ch 10`: `1, 6, 12, 17, 19`; `ch 11`: `1, 2, 5, 13`).

---

## 2. Token-by-Token Hebrew, *Ketiv/Qere*, Lexical Traps & Swete `LXX-B` Verification

- **Numerical & Geographic Accuracy:** Verified all totals and lists against WLC across all 3 tiers (`8:1` 20 yrs; `8:10` 250 overseers + `2:17` 3,600 = 3,850 matching Kings; `8:18` 450 talents; `9:9` 120 talents; `9:13` 666 talents; `9:15–16` 200×600 / 300×300; `9:18–19` 6 steps, 2+12 lions; `9:25` 4,000 stalls / 12,000 horsemen; `9:30` 40 yrs; `11:1` 180,000; `11:6–10` all 15 fortified cities; `11:17` 3/3 yrs; `11:18–21` Mahalath/Abihail/Maacah family, 18 wives, 60 concubines, 28 sons, 60 daughters).
- **Complete *Ketiv/Qere* Registry (`5/5` verified against `sources/morphhb/wlc/2Chr.xml`):**
  1. `8:10` — *Ketiv* `הנציבים` (`n="y"` Yathir yod) / *Qere* `הַנִּצָּבִים` (*overseers*). Followed *Qere*; both cited.
  2. `8:18` — *Ketiv* `אוניות` / *Qere* `אֳנִיּוֹת` (*ships*). Followed *Qere*; both cited.
  3. `9:10` — *Ketiv* `חירם` (*Hiram*) / *Qere* `חוּרָם` (*Huram*). Followed *Qere*; both cited.
  4. `9:29` — *Ketiv* `יעדי` (*Yedi*) / *Qere* `יֶעְדּוֹ` (*Iddo*). Followed *Qere*; both cited.
  5. **`11:18` (substantive)** — *Ketiv* `בן` (*son*) / *Qere* **`בַּת`** (*daughter*, Mahalath daughter of Jerimoth). Followed *Qere*; both cited.
- **Lexical Trap Locks (`6/6` passed):**
  - `8:4` `H4057` `מִדְבָּר` → *wilderness / desert* (zero *mouth*).
  - `8:9` `H7991` `שָׁלִישׁ` → *royal-officers / royal officers / senior military officers* (zero *sistrum*).
  - `8:17` `H359` `אֵילוֹת` → *Eloth* (zero *grove*).
  - `9:11` `H5035` `נֶבֶל` → *harps* (zero *skin-bottle*).
  - `10:6` `H2416` `חַי` → *alive / during his lifetime* (zero *kinsfolk*).
  - `11:15` `H8163` `שָׂעִיר` → *goat-demons* (`OAV`) / *goat-idols* (`OLV`/`ODV`).
- **Strong’s Tag Cross-Check:** Programmatic verification of every `H####` cited in `exegetical_note` against `data/ot/2CH/ch_08..11.json` returned **`0` mismatches**.
- **Swete `LXX-B` Citation Check (`2Ch` & `1Ki`):** Every cited Greek form verified directly against `sources/LXX-Swete-1930/` (including `8:4` `Θοεδομόρ` / `πόλεις τὰς ὀχυράς` [Swete prints `πὸλεις`], `9:4` `οἰνοχόων αὐτοῦ, καὶ στολισμὸν αὐτῶν` / `τὰ ὁλοκαυτώματα ἃ ἀνέφερεν`, `9:7` vs `1Ki 10:8` `αἱ γυναῖκές σου`, `9:25` vs `1Ki 10:29` `τέσσαρες χιλιάδες θήλειαι ἵπποι`, `10:14` `Ὁ πατήρ μου ἐβάρυνεν`, `10:16` absence of `εἶδεν` and `βλέπε` vs `1Ki 12:16` `βόσκε`, `10:17–18` `Ἰεροβοάμ` slip & `Ἁδωνειράμ`, `11:14` `ἐξέβαλλεν`, `11:15` `τοῖς εἰδώλοις καὶ τοῖς ματαίοις`, `11:16` `καὶ ἐξέβαλεν αὐτούς`, `11:18` `θυγατέρα` / `Βαίαν`, `11:20` `Ἰεθθεί`/`Ἐμμώθ`, `11:21` `παλλακὰς τριάκοντα`, `11:23` `ηὐξήθη`).

---

## 3. Itemized Surgical Edits Applied (`15` edits, `14` verses, `0` main-text changes)

No theological, lexical, versification, or poetry errors were found in `OAV`, `OLV`, or `ODV`. All edits were strictly surgical cleanups inside `exegetical_note` to remove internal pipeline/editorial meta-language (plus one phonological precision tweak at `8:15`):

| Ref | Field | Before | After | Reason |
|---|---|---|---|---|
| `8:1` | `exegetical_note` | `18 prose verses (291 WLC tokens)` | `18 prose verses (291 Hebrew words)` | Public note hygiene (`WLC tokens`) |
| `8:10` | `exegetical_note` | `; primary tiers follow Qere.` | `; this translation follows Qere.` | Public note hygiene (`primary tiers`) |
| `8:15` | `exegetical_note` | `assimilated before initial mem.` | `elided before initial mem.` | Phonological precision (haplography/elision of `מִן`) |
| `8:18` | `exegetical_note` | `; primary tiers follow Qere.` | `; this translation follows Qere.` | Public note hygiene (`primary tiers`) |
| `9:1` | `exegetical_note` | `31 prose verses (486 WLC tokens)` | `31 prose verses (486 Hebrew words)` | Public note hygiene (`WLC tokens`) |
| `9:4` | `exegetical_note` | `Primary tiers follow MT vocalization.` | `This translation follows MT vocalization.` | Public note hygiene (`Primary tiers`) |
| `9:10` | `exegetical_note` | `; primary tiers follow Qere.` | `; this translation follows Qere.` | Public note hygiene (`primary tiers`) |
| `9:29` | `exegetical_note` | `; primary tiers follow Qere.` | `; this translation follows Qere.` | Public note hygiene (`primary tiers`) |
| `9:30` | `exegetical_note` | `Preserves locked מָלַךְ (H4427, ‘reign’).` | `Preserves מָלַךְ (H4427, ‘reign’).` | Public note hygiene (`locked`) |
| `10:1` | `exegetical_note` | `(18 prose + 1 locked poetic verse at v. 16; 311 WLC tokens)` | `(18 prose + 1 poetic verse at v. 16; 311 Hebrew words)` | Public note hygiene (`locked`, `WLC tokens`) |
| `10:14` | `exegetical_note` | `Primary tiers follow MT.` | `This translation follows MT.` | Public note hygiene (`Primary tiers`) |
| `10:17` | `exegetical_note` | `(preserving locked מָלַךְ H4427)` | `(preserving מָלַךְ H4427)` | Public note hygiene (`locked`) |
| `11:1` | `exegetical_note` | `23 prose verses (293 WLC tokens)` | `23 prose verses (293 Hebrew words)` | Public note hygiene (`WLC tokens`) |
| `11:1` | `exegetical_note` | `Preserves locked מַמְלָכָה (H4467, ‘kingdom’).` | `Preserves מַמְלָכָה (H4467, ‘kingdom’).` | Public note hygiene (`locked`) |
| `11:18` | `exegetical_note` | `; primary tiers follow Qere.` | `; this translation follows Qere.` | Public note hygiene (`primary tiers`) |

*(Post-edit re-verification: `export_bible.audit_ot_chapter` returned `([], [])` on all 4 chapters; `10:16` confirmed `[6, 6, 6]`; hygiene/bad-gloss/quote scan returned `0` findings; `auditor_model` remains `""` on all 4 chapters.)*
