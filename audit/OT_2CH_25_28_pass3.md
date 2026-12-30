# Pass 3 Audit Report — 2 Chronicles (`2CH`) 25–28 (Batch `B7`)

- **Scope:** `2CH` chapters `25`, `26`, `27`, `28` (`87` prose verses, `1,441` WLC/OSHB tokens)
- **Protocol:** Strict Two-Stage Blind Back-Translation Audit (Stage 1: English-only extraction from `translations/ot/2CH/ch_25..28.json` prior to inspecting source Hebrew/LXX/notes; Stage 2: full token, morphology, Swete `LXX-B`, `brief_2CH.md`, and apparatus cross-check)
- **Governance:** `CHARTER.md` v2.0
- **Auditor Stamp Applied (`ch_25..28.json`):** `Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)`
- **Final Gate Verdict:** **PASS (`([], [])` on `export_bible.audit_ot_chapter` across all 4 chapters)**

---

## 1. Per-Chapter Quantitative Verification

| Ch | Vv | Tokens | `H3068` (MT / OAV / OLV / ODV) | `H430` | `H136` | K/Q (v/p) | `LXX-B` | `is_poetry` | `\n` | `audit_ot_chapter` |
|---:|---:|---:|---|---:|---:|---:|---:|---:|---:|---|
| `25` | `28` | `493` | `6 / 6 / 6 / 6` | `12` | `0` | `1/1` (`25:17`) | `28/28` | `0` | `0` | `([], [])` |
| `26` | `23` | `369` | `10 / 10 / 10 / 10` | `6` | `0` | `4/4` (`26:3, 7, 11, 21`) | `23/23` | `0` | `0` | `([], [])` |
| `27` | `9` | `129` | `4 / 4 / 4 / 4` | `1` | `0` | `0/0` | `8/9` (`27:8` blank) | `0` | `0` | `([], [])` |
| `28` | `27` | `450` | `15 / 15 / 15 / 15` | `10` | `0` | `0/0` | `27/27` | `0` | `0` | `([], [])` |
| **Total** | **`87`** | **`1,441`** | **`35 / 35 / 35 / 35`** | **`29`** | **`0`** | **`5/5`** | **`86/87`** | **`0`** | **`0`** | **`4/4 PASS`** |

All `is_paragraph_start` counts (`7 / 4 / 2 / 7`), `H3068` verse lists, `H430` verse lists, and `x-paseq` notes (`25:16; 26:15, 17, 21; 28:7`) verified exact against `data/ot/2CH/ch_25..28.json` and `sources/morphhb/wlc/2Chr.xml`.

---

## 2. Hard Locks & Textual-Critical Checklist

- **`LORD` (all-caps):** `0` hits across all tiers and notes.
- **`tzaraat` HARD LOCK (`26:19, 20, 21 [2×], 23`):** **PASS** — `skin-disease` / `skin disease` / `afflicted with a skin disease` across all 3 tiers (`5/5` tokens: `H6883` + `4× H6879`); **`0` occurrences** of `leprosy`, `leper`, `lepers`, or `leprous` anywhere in text or notes.
- **`5/5` Ketiv/Qere:** **PASS** — primary tiers follow *Qere*, and both *Ketiv* and *Qere* are explicitly cited in `exegetical_note` at `25:17` (`לך` / `לְכָה`), `26:3` (`יכיליה` / `יְכָלְיָה`), `26:7` (`הערביים` / `הָעַרְבִים`), `26:11` (`יעואל` / `יְעִיאֵל`), and `26:21` (`החפשות` / `הַחָפְשִׁית`, *separate house* in `OLV`, *house of separation* in `OAV`, *isolated residence* in `ODV`).
- **Key lexical & morphological locks:**
  - `25:15` & `28:11` `אַף` (`H639`) = *anger* (false `HTa` tags avoided).
  - `25:19` `עִמָּךְ` & `הִכִּיתָ` = masculine `2ms` (false `Sp2fs` avoided; blended quote explained in note).
  - `25:18` prose fable = *thistle* (`הַחוֹחַ`) / *wild-beast* / *wild beast* / *wild animal* (`חַיַּת הַשָּׂדֶה`).
  - `25:26` `exegetical_note` explicitly cites omitted Greek `βασιλέων`.
  - `26:2` = *Eloth* across all tiers.
  - `26:10` = *fertile fields* locked across all tiers (`OAV` aligned to `fertile-fields`; see §3).
  - `27:8` `exegetical_note` accurately documents Codex Vaticanus (`LXX-B`) omission of duplicate accession formula.
  - `28:15` = `OLV`/`ODV` *anointed them with oil* (`וַיְסֻכוּם`, `H5480`); `OAV` *anointed them*.
- **Qumran / DSS extant bound (`4Q118`):** **PASS** — cited **exclusively at `28:27`** (`0` DSS mentions in `25:1–28:26`).
- **Public note & typography hygiene:** **PASS** — `0` internal filenames, `0` raw XML/OSHB tags, `0` meta-language (`locked`, `primary tiers`, `Overrides`, `WLC`, `OAV`/`OLV`/`ODV`, `Sp2fs`, `HTa`), `0` ASCII quotes, `0` unbalanced speech quotes, `0` stray `*`/`_`/`\``, `0` `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, `0` doubled words, `0` mixed scripts.

---

## 3. Stage 1 Blind Back-Translation Observations & Surgical Edits Applied

Two genuine, source-verified surgical edits were applied directly to the translation JSON files:

1. **`2CH 25:4` (`OLV` + `exegetical_note`) — Qal `יָמוּתוּ` vs. Deut 24:16 Hophal:**
   - **Stage 1 flag:** `OLV` shifted the first two verbs to passive (*“will not be put to death”*) while keeping the third active (*“will die”*), despite identical Hebrew forms in `OAV`.
   - **Stage 2 verification:** MT `2 Chr 25:4` reads three active Qal yiqtol 3mp forms of `מוּת` (`יָמוּתוּ`, tokens 15, 21, 27), contrasting with the three passive Hophal forms in `Deut 24:16` (`יוּמְתוּ` / `יוּמָתוּ`, tokens 2, 8, 13).
   - **Edit applied (`ch_25.json`):** Updated `OLV` to *“Fathers will not die for their children, nor will children die for their fathers; rather, each one will die for his own sin.”* Added concise note on the Qal vs. Deut 24:16 Hophal distinction in `exegetical_note`.

2. **`2CH 26:10` (`OAV`) — `fertile-fields` cross-tier alignment:**
   - **Stage 1 flag:** `OAV` read `fertile-lands` while `OLV` and `ODV` read `fertile fields`.
   - **Edit applied (`ch_26.json`):** Aligned `OAV` `fertile-lands` → `fertile-fields` for full cross-tier consistency on `וּבַכַּרְמֶל`.

### Other Stage 1 Flags Verified Clean (No Edit Needed)
- **`25:8` (`כִּי אִם` crux):** `OAV` explicitly brackets `[by] yourself` and `[otherwise]` for the adversative reading, while `OLV`/`ODV` follow the ironic-concessive reading matching Swete `LXX-B`; `exegetical_note` documents both clearly.
- **`25:16` (`יָעַץ` triple wordplay):** `OAV` preserves all 3 (*counselor / counseled / counsel*); `OLV` idiomatically renders *determined* for the middle verb; note explains the full pun.
- **`25:18` (`חַיַּת הַשָּׂדֶה`):** `OAV` retains *wild-beast of the field*; `OLV`/`ODV` idiomatically compress to *wild beast* / *wild animal*.
- **`25:23` (`שַׁעַר הַפּוֹנֶה`):** `OAV` preserves *Turning Gate*; `OLV`/`ODV` read *Corner Gate* matching `2 Kgs 14:13`, `2 Chr 26:9`, and Swete `πύλης γωνίας`; note cites both.
- **`27:5` (elliptical barley unit):** `OAV`/`OLV` mirror MT ellipsis (*ten thousand of barley*); `ODV` supplies *kors*.
- **`28:20` (`וַיָּצַר לוֹ`):** Note correctly cites `צָרַר H6887/H6696` (OSHB tags `H6696`, BDB parses under `צָרַר`).
- **`28:27` (`4Q118`):** Accurately scoped to `2 Chr 28:27–29:3`, late 1st c. BCE, *DJD XVI*.
- **Chapter `26:1` / `28:1` notes & Swete quotes:** Cross-checked programmatically; `0` factual discrepancies.

---

## 4. Stamp & Final Verification

Stamped `auditor_model` on `ch_25.json`, `ch_26.json`, `ch_27.json`, and `ch_28.json` with:
```
Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)
```
Re-ran `export_bible.audit_ot_chapter` and full programmatic regression suite post-edit: **all 4 chapters (`87` vv, `1,441` tokens) passed with `([], [])` and zero violations.**
