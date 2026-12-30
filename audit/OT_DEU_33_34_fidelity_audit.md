# Pass 2A Fidelity & Lexical Audit Report — Deuteronomy 33–34 (`DEU 33–34`)

> **Scope:** `DEU 33` (29 verses, 337 WLC tokens — *Blessing of Moses*) and `DEU 34` (12 verses, 176 WLC tokens — *Death & Epitaph of Moses, closing chapter of the Pentateuch*) — **41 verses total, 513 WLC tokens**.
> **Files Audited & Edited:** `json/ot/DEU/ch_33.json`, `json/ot/DEU/ch_34.json`.
> **Status:** **PASS — 0 Errors, 0 Warnings** (`export_bible.audit_ot_chapter` returns `([], [])` on both chapters). `auditor_model` intentionally left `""` (reserved for Pass 3).

---

## 1. Automated & Hard-Lock Verification Summary

| Gate / Hard Lock | `DEU 33` | `DEU 34` | Status |
| :--- | :---: | :---: | :---: |
| **Verses / WLC Tokens** | 29 / 337 | 12 / 176 | PASS |
| **`H3068` (`יהוה`: `OAV` `YHWH` / `OLV` `Yahweh` / `ODV` `Yahweh`)** | **8 / 8 / 8** (`vv. 2, 7, 11, 12, 13, 21, 23, 29`) | **7 / 7 / 7** (`vv. 1, 4, 5[2×], 9, 10, 11`) | PASS |
| **Forbidden all-caps `LORD`** | 0 | 0 | PASS |
| **`34:6` Zero `YHWH`/`Yahweh` across all 3 tiers** | — | **0 / 0 / 0** (MT sg. *he buried him*) | PASS |
| **`H430` / `H410` Divine Epithets** | `33:1` *man of God* (`H430`), `33:26` *God* (`H410`), `33:27` *eternal God* (`H430+H6924`) | `0× H430`, `0× H410` | PASS |
| **Poetry & Line-Count Parity (`brief_27_34.md` §3.2)** | `33:1` prose (`0` `\n`); **`33:2–29` (`28/28` poetic, exact `OAV=OLV=ODV` line counts)** | `34:1–12` prose (`12/12`, `0` `\n`) | PASS |
| **Masoretic *Ketiv/Qere* Hard Locks** | `33:2` (`אשדת`/`אֵשׁ דָּת`), `33:9` (`בנו`/`בָּנָיו`) — both *Qere* in tiers + both *K/Q* & witnesses documented | None (`0`) | PASS |
| **`33:17` `רְאֵם` (`H7214`) Zoological Lock** | `wild-ox` (`OAV`) / `wild ox` (`OLV`, `ODV`); `0` `unicorn` in tiers | — | PASS |
| **Word-Count Ratios (`[0.85, 4.20]`)** | All 29 vv inside bounds (incl. 5-token `33:25`: `OAV 14w [2.80]`, `OLV 16w [3.20]`, `ODV 15w [3.00]`) | All 12 vv inside bounds | PASS |
| **Formatting (ASCII quotes, curly balance, `[...]` in `OLV`/`ODV`, `shall`/contractions in `ODV`, doubled words, markdown `*`/`_`)** | **0 defects** (double-quote nesting depth `0` across all 3 tiers; `is_poetry` underscores removed) | **0 defects** (double-quote nesting depth `0`; `is_poetry` underscore removed) | PASS |
| **`export_bible.audit_ot_chapter`** | `([], [])` | `([], [])` | PASS |
| **`auditor_model` preserved blank** | `""` | `""` | PASS |

---

## 2. Surgical Edits Applied (5 Itemized Fixes)

All edits are genuine, source-verified fixes applied directly to `ch_33.json` and `ch_34.json`:

1. **`DEU 33:1` (`exegetical_note`):**
   - **Before:** `(strictly is_poetry: false)`
   - **After:** `(strictly prose)`
   - **Reason:** Removes raw JSON key containing an underscore (`_`) from reader-facing `exegetical_note` (markdown/clean-prose hygiene).
2. **`DEU 33:2` (`exegetical_note`):**
   - **Before:** `(is_poetry: true, 6 lines across all tiers)`
   - **After:** `(six poetic lines across all tiers)`
   - **Reason:** Removes raw JSON key containing an underscore (`_`) from reader-facing `exegetical_note`.
3. **`DEU 33:2` (`dynamic`, line 5):**
   - **Before:** `advancing with ten thousands of holy ones,`
   - **After:** `advancing from among ten thousands of holy ones,`
   - **Reason:** Preserves the Hebrew directional/partitive preposition `מִן` (`מֵרִבְבֹת קֹדֶשׁ` = *from ten thousands of holiness/holy ones*) rather than silently borrowing Swete LXX’s `σύν` (*with*). Keeps line count at 6 and cadence crisp.
4. **`DEU 33:15` (`exegetical_note`):**
   - **Before:** `creating the identical poetic pair הַרְרֵי־קֶדֶם // גִּבְעוֹת עוֹלָם found here`
   - **After:** `creating a parallel poetic pair to הַרְרֵי־קֶדֶם // גִּבְעוֹת עוֹלָם found here`
   - **Reason:** Source verification against `data/ot/GEN/ch_49.json` (`49:26`) confirms SP/LXX read `הַרְרֵי עַד` (*mountains of eternity*) rather than lexically identical `הַרְרֵי־קֶדֶם` (*mountains of antiquity*). It is an equivalent/parallel poetic pair, not lexically identical.
5. **`DEU 34:1` (`exegetical_note`):**
   - **Before:** `(all is_poetry: false, 0 line breaks)`
   - **After:** `(0 line breaks)` (following `12 strictly prose verses `)
   - **Reason:** Removes raw JSON key containing an underscore (`_`) from reader-facing `exegetical_note` without introducing redundant phrasing.

---

## 3. Token-Level Morphology, Glossary, Crux & Lexical Spot-Audit Highlights

### 3.1 `DEU 33` (29 Verses, 337 Tokens)
- **`33:1`:** First biblical occurrence of `אִישׁ הָאֱלֹהִים` (*man of God*, `H376+H430`); locked `בָּרַךְ` (`H1288`). Prose superscription (`is_poetry: false`, `0` `\n`).
- **`33:2`:** **K/Q #1 (`אשדת` / `אֵשׁ דָּת`)** — all 3 tiers follow *Qere* (`a fire of law [fiery law]` / `fiery law`). Note transparently presents (1) *Qere* `אֵשׁ דָּת`, (2) *Ketiv* `אשדת`, (3) Swete LXX `ἐκ δεξιῶν αὐτοῦ ἄγγελοι μετ᾽ αὐτοῦ` (`Acts 7:53; Gal 3:19; Heb 2:2`), and (4) SP `אש דת`. Greek citations (`σὺν μυριάσιν Κάδης`, `ἡμῖν`) verified verbatim against `data/ot/DEU/ch_33.json`. `ODV` line 5 tightened to preserve `מִן`.
- **`33:3`:** All 3 OT hapaxes verified directly against `data/ot/` (`H2245` = `OT=1`, `H8497` = `OT=1`, `H1703` = `OT=1`). Enallage (3rd→2nd person) and `עַמִּים` override verified.
- **`33:4–5`:** `H6952` `קְהִלָּה` verified `OT=2` (`DEU 33:4; NEH 5:7`); `H3484` `יְשֻׁרוּן` verified `OT=4` (`DEU 32:15; 33:5, 26; ISA 44:2`). Overrides on `רָאשֵׁי`, `עָם`, `שִׁבְטֵי` verified.
- **`33:6`:** Double-duty `אַל` across both cola accurately rendered across all 3 tiers (`and let [not] his men be a [small] number` / `and let not his men be few` / `and may his people never be few in number`). Concessive alternative and Simeon omission (plus `LXX-A` `Συμεών`) documented.
- **`33:7`:** `H3068` `1/1/1`; `יָדָיו רָב לוֹ` (`contends for himself` / `fights for his cause`) and `עֵזֶר` (`H5828`, `1st of 3×` in DEU, verified `OT=21, DEU=3`) accurate; `צַר` (`H6862c` *adversaries*) override verified.
- **`33:8`:** Order `Thummim and your Urim` preserved across all 3 tiers; `4Q35` (`33:8–22`), `4Q175` (`lines 14–20`), and Swete LXX (`Δότε Λευεὶ ...`) variant `הבו ללוי` documented accurately. `חָסִיד` (`H2623`) verified sole Torah occurrence (`OT=32, Torah=1`).
- **`33:9`:** **K/Q #2 (`בנו` / `בָּנָיו`)** — all 3 tiers follow *Qere* plural (`his sons` / `his children`); note explicitly documents *Ketiv* `בנו` + *Qere* `בָּנָיו` + `SP`/`4Q35`/`4Q175`/Swete LXX `τοὺς υἱοὺς αὐτοῦ`. Qatal `שָׁמְרוּ` vs. Yiqtol `יִנְצֹרוּ` preserved in `OAV`.
- **`33:10`:** `יוֹרוּ` (`H3384b` = `teach`, overriding `shoot; pour`), `קְטוֹרָה` (`H6988`, verified `OT=1`), `בְּאַפֶּךָ` (`before your [sg.] nostrils [face]` / `before you`, contrasting LXX `ἐν ὀργῇ σου`), `כָּלִיל` (`whole-burnt-offering` / `whole burnt offerings`).
- **`33:11`:** `H3068` `1/1/1`; `קָמָיו` & `יְקוּמוּן` overrides verified (`Leb Qamay`). Note uses clean accented Greek `κάταξον ὀσφύν` (avoiding source OCR grave typo `κὰταξον`).
- **`33:12`:** `H3068` `1/1/1`; `חֹפֵף` (`H2653`, verified `OT=1`); doubled locked `שָׁכַן` (`H7931`).
- **`33:13–17`:** `H3068` `1/1/1` (`v. 13`); `מֶגֶד` (`H4022`, verified `5×` in `33:13–16`, `OT=8` with `SNG 4:13, 16; 7:14`); `גֶּרֶשׁ` (`H1645`, verified `OT=1`); `GEN 49:25–26` echoes intact (`33:15` note wording sharpened from *identical* to *parallel*); `סְנֶה` (`H5572`, verified `OT=6`: `EXO 3:2[3×], 3, 4; DEU 33:16`); **`33:17` `רְאֵם` locked `wild ox` across all 3 tiers (`0` `unicorn` in tiers)**.
- **`33:18–25`:** `שֶׁפַע` (`H8228`, `OT=1`), `שְׂפוּנֵי` (`H8226`, `OT=1`), `זָנַק` (`H2187`, `OT=1`), `דָּרוֹם` (`H1864`, `OT=17, Torah=1`), `מִנְעָל` (`H4515`, `OT=1`), `דֹּבֶא` (`H1679`, `OT=1`) — **ALL verified against `data/ot/`!** `H3068` `1/1/1` at `v. 21` and `v. 23`. `33:25` 5-token bicolon cleanly within ratio bounds. All Psalm refs (`Ps 4:6; 51:21; 68:5, 27, 34; 18:45; 66:3; 81:16`) verified as consistent **MT versification**.
- **`33:26–29`:** `H410` `God` (`33:26`), `H430+H6924` `eternal God` & `everlasting arms` (`33:27`), `עֵין יַעֲקֹב` `fountain/spring of Jacob` (`33:28`), sole Torah `אַשְׁרֶיךָ` (`H835`, verified `OT=45, Torah=1`), `H3068` `1/1/1`, and `#15` `לָךְ` pausal `Sp2fs` correctly translated **2ms** (`33:29`).

### 3.2 `DEU 34` (12 Verses, 176 Tokens)
- **`34:1–4`:** Strictly prose (`0` `\n`). `H3068` `1/1/1` at `v. 1` and `v. 4`. Geographic sweep (`Gilead`, `Dan`, `Naphtali`, `Ephraim`, `Manasseh`, `Judah`, `Western/Mediterranean Sea`, `Negeb`, `Jordan valley/plain`, `Jericho`, `Zoar`) accurate; locked `זֶרַע` (`seed [offspring]` / `offspring`) preserved at `v. 4`.
- **`34:5`:** `H3068` `2/2/2`; `עֶבֶד־יְהוָה` (`servant of YHWH/Yahweh`, exact construct title first appearance in Scripture) and `עַל־פִּי יְהוָה` (`by [the] mouth [command] of YHWH` / `by the command of Yahweh` / `just as Yahweh had commanded`).
- **`34:6`:** **`H3068` `0/0/0`!** All 3 tiers faithfully render MT singular `וַיִּקְבֹּר אֹתוֹ` (*he buried him*) with **zero `YHWH`/`Yahweh`**. Note documents implied subject Yahweh, Swete LXX plural `καὶ ἔθαψαν αὐτόν` (`they buried him`), transliteration `ἐν Γαί`, omission of `בְּאֶרֶץ מוֹאָב`, and `Jude 9`.
- **`34:7`:** `כָהֲתָה` (`H3543a`, overriding `rebuke`) rendered `grown-dim` / `undimmed` / `still clear`; hapax `לֵחֹה` (`H3893`, verified `OT=1`) rendered `vigor [freshness]` / `vigor` / `natural vigor`.
- **`34:8–9`:** Thirty-day mourning and Swete LXX plus (`ἐπὶ τοῦ Ἰορδάνου κατὰ Ἰερειχώ`) accurate; `רוּחַ חָכְמָה` (*spirit of wisdom*) across all 3 tiers (`34:9`), `H3068` `1/1/1`.
- **`34:10–12`:** `H3068` `1/1/1` (`v. 10`, `v. 11`). Canonical closure totals verified directly against `data/ot/`: **`DEU H3068 = 548`**, **`Torah H3068 = 1,815 + H3069 = 4 + H3050 = 2 = 1,821`**.

---

## 4. Qumran / Masada Extant-Bounds Verification (`brief_27_34.md` §8.1)

Every single Judaean Desert manuscript citation in `ch_33.json` and `ch_34.json` was extracted programmatically and verified against `brief_27_34.md` §8.1:

| Manuscript | Verified Extant Bounds | Citations Found in `DEU 33–34` Notes | Lacuna Violations |
| :--- | :--- | :--- | :---: |
| **`4QDeutˡ` (`4Q39`)** | `33:1–2`; `34:4–6, 8` | `33:1` (bounds summary), `33:2`, `34:1` (bounds summary), `34:4, 5, 6, 8` | **0** |
| **`4QDeutᶜ` (`4Q30`)** | `33:3` | `33:1` (bounds summary), `33:3` | **0** |
| **`4QDeutʰ` (`4Q35`)** | `33:8–22` | `33:1` (bounds summary), `33:8–22`, `33:23` (notes it *ended at v. 22*) | **0** |
| **`4Q175` (*Testimonia*)** | quotes `33:8–11` (parabiblical) | `33:1` (bounds summary), `33:8–11`, `34:10` (messianic *Prophet like Moses* note, not claiming `34:10` extant!) | **0** |
| **`MasDeut` (`Mas1c`)** | `33:17–24`; `34:2–6` | `33:1` (bounds summary), `33:17–24`, `34:1` (bounds summary), `34:2–6` | **0** |

**Zero lacuna citations. Zero forgery citations.**

---

## 5. Final Sign-Off

`DEU 33–34` (**41 verses**) passes all Pass 2A Fidelity, Lexical, Morphological, Text-Critical, Poetic Lineation, Divine-Name, *Ketiv/Qere*, and Formatting gates with **0 errors and 0 warnings**. Ready for Pass 2B / Pass 3 final review and `auditor_model` stamping.
