# Pass 2B Literary, Register & Clean-Room Audit — 2 Kings (`2KI`) 13–16

- **Scope:** `translations/ot/2KI/ch_13.json` – `ch_16.json` (`112` prose verses, `0` poetic verses)
- **Governance:** `CHARTER.md` v2.0, `data/ot/2KI/brief_2KI.md`, `data/ot/glossary_historical.json`
- **Status:** **PASS — `0` errors, `0` warnings** across all 4 chapters (`auditor_model` left `""` for Pass 3)
- **Edits Applied:** **`116` field edits** across **`112` verses** (`112` `literary`, `4` `dynamic`)

## Summary of Edits by Chapter

| Chapter | Verses | Fields Edited | Key Literary / Clean-Room / Register Upgrades |
|---|---:|---:|---|
| **`2KI 13`** | 25 | **27** (`25` OLV, `2` ODV) | Removed **`behold`** in `13:21` OLV; eliminated stale KJV/ESV cadences across the regnal frames (`13:1–2, 8–13, 24`), Aramean oppression (`13:3–7, 22–23`), Elisha’s deathbed arrow sign-act (`13:14–19`), Moabite raiders & tomb revival (`13:20–21`), and Jehoash’s three recoveries (`13:25`). Tightened `13:5` ODV (trimmed unsupported `securely`) and `13:21` ODV (`some Israelites` → `some men`, balanced `man`/`body`). Preserved **`13:3` `anger`** and **`13:14` verbatim `2KI 2:12` cry** across all 3 tiers. |
| **`2KI 14`** | 29 | **29** (`29` OLV) | Replaced stale KJV/ESV regnal formulas (`14:1–3, 15–18, 23–24, 28–29`), Deuteronomic citation frame (`14:6`), Valley of Salt (`14:7`), Amaziah–Jehoash challenge & thistle-and-cedar fable (`14:8–14`), Lachish coup (`14:19–22`), and Jeroboam II/Jonah oracle (`14:25–27`). Replaced KJV/ESV archaism `bond or free` (`14:26` OLV) with fresh `neither captive nor free`. Preserved **`14:10` `2ms`** and multi-verse quotation (`14:9–10` opening/closing curly double quotes). |
| **`2KI 15`** | 38 | **38** (`38` OLV) | Removed **`4×` `behold`** in `15:11, 15, 26, 31` OLV (`they stand written` for demonstrative `הִנָּם כְּתֻבִים`); removed **`came to pass`** archaism in `15:12` OLV (`And so it was.`) and corrected `promise` → `word` (`דְּבַר־יְהוָה`). Freshened all 8 regnal/usurpation frames (`15:1–4, 6–10, 13–14, 17–24, 27–35, 37–38`), Pul/Tiglath-pileser tribute (`15:19–20`, `men of means` for `גִּבּוֹרֵי הַחַיִל`), and northern exile (`15:29`). Preserved **`15:5` `afflicted with a skin disease`**, **`15:16` `because it did not open`**, **`15:25` `royal officer` / `adjutant`**, and **`15:36` no added `and all`**. |
| **`2KI 16`** | 20 | **22** (`20` OLV, `2` ODV) | Restored blunt Hebrew **`bribe`** (`שֹׁחַד`) in `16:8` OLV & ODV (replacing softened `present` / `tribute gift`). Enforced locked **`likeness`** (`H1823` `דְּמוּת`) across all 3 tiers by updating `16:10` ODV (`sketch` → `likeness`) and freshening `16:10` OLV. Kept definite article `the altar` in `16:14` OLV (matching MT `הַמִּזְבֵּחַ`), explicit `King Ahaz` in `16:11` OLV, triple `the king` in `16:12` OLV, and all 4 locked sacrifice terms in `16:13, 15`. Preserved **`16:17` `stone pavement`**. |

## Hard Locks & Typography Verification

- **`export_bible.audit_ot_chapter('2KI', c, src, tr)`:**
  - `13 ([], [])`
  - `14 ([], [])`
  - `15 ([], [])`
  - `16 ([], [])`
- **`H3068` counts (exact parity):** ch 13 `8/8/8`, ch 14 `7/7/7`, ch 15 `10/10/10`, ch 16 `6/6/6` (`31×` total); `OAV` = `YHWH`, `OLV`/`ODV` = `Yahweh`, **`0` all-caps `LORD`**.
- **`15:5` `tzaraat` (`H6879`):** `afflicted-with-skin-disease` (OAV) / `afflicted with a skin disease` (OLV/ODV); **`0` matches** for `leprosy|leper|lepers|leprous` across all 4 files (tiers + notes).
- **Register gates:** `0` `behold` in `OLV` (down from `5`), `0` `shall` in `ODV`, `0` contractions in `OLV`/`ODV`, `0` single `[...]` in `OLV`/`ODV`, `0` `came to pass` in `OLV`/`ODV` (down from `1`).
- **Pass 2A locks verified:**
  - `13:3` `anger`: `True` (all 3 tiers)
  - `13:14` verbatim match to `2KI 2:12`: `True` (all 3 tiers)
  - `14:10` `2ms`: `True` (multi-verse quote `14:9–10` balanced across the pair)
  - `15:16` `because it did not open`: `True` (OAV/OLV exact)
  - `15:25` `royal officer` / `adjutant`: `True` (OAV `adjutant`, OLV `royal officer`)
  - `15:36` no added `and all`: `True` (all 3 tiers)
  - `16:10` `likeness`: `True` (all 3 tiers, matching `H1823` lock)
  - `16:17` `stone pavement`: `True` (OAV `pavement of stones`, OLV/ODV `stone pavement`)
- **`K/Q` (`11/11`):** `13:6; 14:2, 6, 7, 12, 13; 15:25; 16:6, 15, 17, 18` all follow *Qere* and cite both `Ketiv` and `Qere` in `exegetical_note`.
- **Structure & public-note hygiene:** `112/112` verses `is_poetry: false`, `0` `\n`, `0` positive DSS citations (chapter-opening notes document non-extance only), `0` ASCII quotes, `0` stray `*`/`_`, `0` doubled adjacent words, `0` internal filenames/tags, `auditor_model == ""` on all 4 chapters.
