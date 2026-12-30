# Pass 3 Audit Report — Ezra (`EZR`) Chapters 4–6 (`B2`)

- **Scope:** `EZR 4:1–6:22` (`63` prose verses, `1,125` WLC tokens, `52` Imperial Aramaic verses across `4:8–6:18`)
- **Files audited & stamped:**
  - `translations/ot/EZR/ch_04.json` (`24` vv, `403` tok, `17` Aram vv)
  - `translations/ot/EZR/ch_05.json` (`17` vv, `329` tok, `17` Aram vv)
  - `translations/ot/EZR/ch_06.json` (`22` vv, `393` tok, `18` Aram vv)
- **Auditor stamp (`auditor_model`):** `"Gemini Helium (High) — 5-Pass Committee (2A Fidelity, 2B Literary/Clean-Room, 3 Blind Back-Trans)"`
- **Automated gate (`export_bible.audit_ot_chapter`):**
  - `EZR 4`: `([], [])`
  - `EZR 5`: `([], [])`
  - `EZR 6`: `([], [])`

---

## Stage 1 — Blind Back-Translation Summary (English Only)

All `63` verses (`OAV`, `OLV`, `ODV`) were extracted and read without source text, Hebrew/Aramaic tokens, Swete LXX, or apparatus notes:

- **Samaritan opposition (`4:1–5`):** Returnees rebuild the temple; local adversaries offer joint participation citing worship since Esarhaddon; Zerubbabel, Jeshua, and ancestral heads refuse, invoking Cyrus’s edict; locals demoralize Judah and hire counselors from Cyrus to Darius.
- **Thematic dossier & Artaxerxes’ halt (`4:6–24`):** Accusations under Ahasuerus (`4:6`) and Artaxerxes (`4:7`); Rehum and Shimshai’s petition warning of lost tribute and imperial control (`4:8–16`); Artaxerxes confirms prior rebellion and tribute history and orders work halted (`4:17–22`); work stopped by force until Darius’s second year (`4:23–24`).
- **Tattenai’s inquiry (`5:1–17`):** Haggai and Zechariah prophesy (`5:1`); Zerubbabel and Jeshua resume rebuilding (`5:2`); Tattenai and associates question the elders (`5:3–5`); formal letter to Darius quoting the elders’ historical appeal to Solomon’s temple, the exile, Cyrus’s decree, and Sheshbazzar’s vessels/foundations, requesting an archive search (`5:6–17`).
- **Darius’s decree & dedication (`6:1–18`):** Scroll found at Ecbatana preserving Cyrus’s memorandum (`6:1–5`); Darius orders non-interference, royal-tribute funding, daily sacrificial supplies, and impalement/refuse-heap penalty (`6:6–12`); compliance, completion on Adar 3 (year 6), joyful dedication, and priestly/Levitical organization (`6:13–18`).
- **Passover (`6:19–22`):** Returnees and those separated from surrounding nations celebrate Passover and Unleavened Bread on Nisan 14, giving thanks that Yahweh turned the heart of the “king of Assyria” toward them.

**Stage 1 Blind Flags Carried to Stage 2:**
1. `4:9–11` — elliptical salutation/transition lacking a finite verb before the archival copy begins.
2. `4:18` — `OLV` “read aloud and made plain” vs `ODV` “translated and read aloud” (`מְפָרַשׁ`).
3. `4:21` — `OLV`/`ODV` subordinated coordinate command (`so that this city will not be rebuilt`).
4. `4:22` — `ODV` introduced unsupported `"we"` and softened `damage/harm` to `"the threat"`.
5. `5:4` — first-person plural `"we said"` inside third-person narrative frame; `OLV` added `"directly"` and dropped `"Then"`.
6. `5:6 / 6:6` — `ODV` rendered `Apharsachites` as `"officials"` consistently.
7. `5:15` — nested level-3 double quote inside level-2 single quote (`5:7–17` → `5:11–16` → `5:15`).
8. `6:5` — person shift (`let them restore ... and you shall deposit`).
9. `6:14` — `ODV` plural `"kings of Persia"` vs singular `"king of Persia"`.
10. `6:20` — `ODV` specifies `"the Levites slaughtered"` while `OAV`/`OLV` keep `"they slaughtered"`.

---

## Stage 2 — Source Comparison & Lock Verification

| Gate | Expected | Verified | Status |
|---|---|---|---|
| Prose / line breaks | `63/63` `is_poetry: false`, `0` `\n` | `63/63` `false`, `0` `\n` | PASS |
| `H3068` (`YHWH` / `Yahweh`) | `2 / 0 / 2` (`0` `LORD`) | `2 / 0 / 2` (`4:1, 3; 6:21, 22`), `0` `LORD` | PASS |
| `H430` (`ʾĕlōhîm`) | `4 / 0 / 3` | `4 / 0 / 3` (`4:1, 2, 3[2×]; 6:21, 22[2×]`) | PASS |
| `H426` (`ʾĕlāh`, Aram.) | `1 / 12 / 14` (`27`) | `1 / 12 / 14` (`27`) | PASS |
| `H136` (`ʾădōnāy`) | `0` | `0` | PASS |
| Masoretic *Ketiv/Qere* | `12` vv / `17` pairs follow *Qere*, both cited | `12/12` vv, `17/17` pairs exact in `exegetical_note` (`4:2, 4, 7[2], 9[2], 12[3], 23; 5:1[2], 2, 12, 15; 6:14, 17`); `4:12` *have completed*; `5:15` *these vessels* (`H412`) | PASS |
| Paragraph starts | `8 / 10 / 6` | `ch 4`: `[1,7,8,12,17,18,23,24]`; `ch 5`: `[1,2,3,4,6,8,9,11,13,16]`; `ch 6`: `[1,3,6,13,16,19]` | PASS |
| `5:1` `H5013` | *prophesied* (not *see*) | *prophesied* across all 3 tiers | PASS |
| Language-switch notes | `4:8` & `6:19` (plus `4:7`/`6:18`) | Documented accurately | PASS |
| Locked Aramaic glossary | `H2942` (`15×`), `H6347` (`6×`), `H6600` (`4×`), `H4430` (`37×`), `H1001` (`6:2` *citadel*), `H629` (`4×` *diligently*), `עֲבַר־נַהֲרָה` | Verified across `OAV`/`OLV`/`ODV` (`H1882 = 0` in ch. 4–6) | PASS |
| Thematic & idiom locks | `4:6–23` prolepsis, `4:14` *salt of the palace*, `6:21` Swete note (`τὸ πάσχα` / `εἰς ἀκαθαρσίας`) | All verified accurate against Swete `LXX-B` | PASS |
| `4Q117` (`4QEzra`) bounds | Strictly ONLY `4:2–6, 4:9–11, 5:17–6:5` | `14` hits, **all `14` inside bounds (`0` outside!)** | PASS |
| Word ratio `[0.85, 4.20]` | `0` flags | `0` flags | PASS |
| Public note & text hygiene | `0` ASCII quotes, `0` stray `*`/`_`, `0` meta-tags/XML, `0` `behold`/`shall`/contractions/single `[...]` in `OLV`/`ODV`, `0` doubled words, balanced quotes | Clean across all `63` vv (`5:15` valid level-3 nested double quote inside `5:7–17` → `5:11–16`) | PASS |

**Blind Flag Adjudications (Kept as Rendered):**
- `4:9–11`: Faithfully preserves the Aramaic elliptical transition into the archival copy.
- `4:18`: `מְפָרַשׁ` supports both *plainly* (`OAV`/`OLV`) and *translated* (`ODV`), documented in the note.
- `5:4` (`we said`): Follows MT `אֲמַרְנָא` (`1cp`); Swete `LXX` (`εἴποσαν`) and Peshitta noted.
- `5:6 / 6:6`: `ODV` *officials* matches *frasaka* etymology explained in `5:6` note.
- `5:15`: Valid American English level-3 nested quote (`“ ... ‘ ... “ ... ” ... ’ ... ”`).
- `6:5`: Faithfully preserves MT person shift (`יַהֲתִיבוּן ... וְתַחֵת`); Swete `LXX` passive noted.
- `6:14`: `ODV` plural *kings of Persia* aligns with natural English and Swete `LXX` (`βασιλέων Περσῶν`), while `OAV`/`OLV` keep MT singular (`מֶלֶךְ פָּרָס`); noted.
- `6:20`: `ODV` clarifies Levitical slaughterers per `2 Chr 35:11` (noted); `OAV`/`OLV` keep `"they"`.

---

## Surgical Edits Applied

1. **`EZR 4:21` (`OLV` & `ODV`):** Restored the coordinate imperial prohibition (`וְקִרְיְתָא דָךְ לָא תִתְבְּנֵא`) in place of a subordinate purpose clause:
   - `OLV`: `..., so that this city will not be rebuilt` → `..., and this city must not be rebuilt`
   - `ODV`: `..., so that this city will not be rebuilt` → `...; this city must not be rebuilt`
2. **`EZR 4:22` (`ODV`):** Removed unsupported `"we"` and restored `חֲבָלָא` (`harm/damage`):
   - `Why should we allow the threat to grow and harm the interests of the kings?` → `Why should harm grow and damage the interests of the kings?`
3. **`EZR 4:24` (`exegetical_note`):** Corrected lexical contrast for Aramaic `אֱלָהּ` (`H426`):
   - `distinct from Hebrew H3068 Yahweh` → `the Aramaic counterpart to Hebrew אֱלֹהִים [H430], distinct from the covenant name Yahweh [H3068]`
4. **`EZR 5:4` (`OLV`):** Restored `אֱדַיִן` (`Then`) and trimmed unsupported `"directly"`:
   - `We also asked them directly,` → `Then we also asked them,`

---

## Post-Edit Verdict

**PASS — STAMPED.** All `3` chapters (`EZR 4, 5, 6`) return `([], [])` on `export_bible.audit_ot_chapter`, pass all quantitative/K-Q/Aramaic-glossary/hygiene gates, contain `0` DSS citations outside `4:2–6, 4:9–11, 5:17–6:5`, and carry the exact Pass 3 `auditor_model` stamp.
