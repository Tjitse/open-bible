# Wave 2 Pass 3: Two-Stage Blind Back-Translation Audit — Genesis 12–18

- **Corpus / Scope:** `GEN 12–18` (7 chapters, 159 verses)
- **Files Audited:** `json/ot/GEN/ch_12.json` – `ch_18.json`
- **Source & Governance Checked (Stage 2 only):** `data\ot\GEN\ch_12.json` – `ch_18.json` (WLC/OSHB), `data\ot\glossary_pentateuch.json`, `CHARTER.md` v2.0 (§5)
- **Protocol:** Strict Two-Stage Blind Back-Translation (Stage 1 inspected **only** `verse`, `literary` [`OLV`], and `dynamic` [`ODV`] without reading WLC, `OAV`, `exegetical_note`, `CHARTER.md`, or glossary)
- **Total Surgical Edits Applied:** **11** (across 11 verses in 5 chapters: `GEN 12, 13, 14, 17, 18`; `GEN 15` and `GEN 16` required **0** edits)
- **Post-Edit `audit_ot_chapter` Result:** **0 errors, 0 warnings** across all 7 chapters

---

## 1. Stage 1 Blind Surface & English-Only Pass

All 159 verses (`OLV` and `ODV` only) were extracted blind and audited purely as English prose/poetry for cadence, collocations, pronoun/syntactic ambiguity, omissions/additions, lexical drift, punctuation, and formatting gates.

- **Mechanical Blind Hits:** Zero `LORD`, zero single `[...]`, zero straight ASCII quotes (`'`/`"`), zero doubled words, zero double spaces, zero spaces before punctuation, zero stray markdown characters, zero `shall` in `ODV`, and zero unbalanced parentheses/brackets. The 84 per-verse double-curly-quote hits corresponded strictly to multi-verse speeches, verified balanced at the chapter level.
- **Stage 1 English / Consistency Flags Raised:** 35 items spanning `GEN 12–18` (collocation friction, pleonasm, geographic modifier attachment, suspected omissions/modernisms, adverb stacking, intra-chapter lexical drift, syntactic ambiguity, and stylistic queries).

---

## 2. Stage 2 WLC-Verified Surgical Edits Applied (11 Edits)

Every Stage 1 flag was verified against raw WLC Hebrew, OSHB morphology, `OAV`, `exegetical_note`, `CHARTER.md` §5, and `glossary_pentateuch.json`. Only **genuine, WLC-verified defects** were edited; intentional Pass 2B clean-room originality choices were preserved untouched.

| # | Ref | Tier | Category | WLC Basis & Rationale | Before | After |
|---|---|---|---|---|---|---|
| 1 | `GEN 12:8` | `OLV` | Bad collocation | `וַיַּעְתֵּק` (Hiphil `עָתַק`, H6275): *shifted* is awkward for pastoral relocation; *moved on* is natural and aligns with `OAV`/`ODV`. | From there he **shifted** to the hill country east of Bethel | From there he **moved on** to the hill country east of Bethel |
| 2 | `GEN 12:18` | `OLV` | Pleonasm / ungrounded noun | `מַה־זֹּאת עָשִׂיתָ לִּי`: demonstrative `זֹּאת` (*this*) has no noun *deed*; removes pleonastic *deed you have done* and matches `OAV`. | “What is this **deed** you have done to me? | “What is this you have done to me? |
| 3 | `GEN 13:2` | `OLV` | Bad collocation | `כָּבֵד מְאֹד` (H3513 + H3966): *deeply wealthy* is an unnatural English collocation and echoed `13:13` *deeply wicked*. | Now Abram was **deeply** wealthy in livestock, silver, and gold. | Now Abram was **very** wealthy in livestock, silver, and gold. |
| 4 | `GEN 13:10` | `OLV` | Modifier mis-attachment | `בֹּאֲכָה צֹעַר` modifies `כִּכַּר הַיַּרְדֵּן` (*valley of the Jordan*), NOT *the land of Egypt*. Trailing *toward Zoar* implied Zoar was in Egypt; reordered to match geography and `exegetical_note`. | Lot lifted his eyes and surveyed the entire valley of the Jordan—how thoroughly watered it was before Yahweh destroyed Sodom and Gomorrah, like the garden of Yahweh, like the land of Egypt, **toward Zoar**. | Lot lifted his eyes and surveyed the entire valley of the Jordan, **as far as Zoar**—how thoroughly watered it was before Yahweh destroyed Sodom and Gomorrah, like the garden of Yahweh, like the land of Egypt. |
| 5 | `GEN 14:15` | `ODV` | Omission + anachronistic jargon | `וַיֵּחָלֵק עֲלֵיהֶם לַיְלָה הוּא וַעֲבָדָיו וַיַּכֵּם`: `ODV` omitted `הוּא וַעֲבָדָיו` (*he and his servants*) and injected modern military jargon (*tactical groups*). Restored subject phrase, replaced jargon with timeless *separate groups*, and tightened *routed their forces* → *routed them* (matching `וַיַּכֵּם`). | Under cover of night, Abram split his **men into tactical groups** to attack them; he routed **their forces** and chased them as far as Hobah, north of Damascus. | Under cover of night, Abram split his **forces—himself and his servants—into separate groups** to attack them; he routed **them** and chased them as far as Hobah, north of Damascus. |
| 6 | `GEN 17:2` | `OLV` | Awkward adverb stacking | `וְאַרְבֶּה אוֹתְךָ בִּמְאֹד מְאֹד` (H3966 bis): comma-stacked *abundantly, vastly* reads awkwardly (and reversed `17:20` *vastly and abundantly*). Unified on dignified *exceedingly*. | that I may set my covenant between me and you, and multiply you **abundantly, vastly**.” | that I may set my covenant between me and you, and multiply you **exceedingly**.” |
| 7 | `GEN 17:13` | `OLV` | Intra-chapter lexical drift | `וּמִקְנַת כַּסְפֶּךָ` (`כֶּסֶף`, H3701): `OLV` alternated *silver* (`17:12, 23`) / *money* (`17:13, 27`) within the same legal formula (`OAV` = *silver* 4×; `ODV` = *money* 4×). Standardized `OLV` to *silver*. | Both he who is born in your house and he who is bought with your **money** shall surely be circumcised. | Both he who is born in your house and he who is bought with your **silver** shall surely be circumcised. |
| 8 | `GEN 17:14` | `OLV` | Omitted anatomical phrase | `אֲשֶׁר לֹא־יִמּוֹל אֶת־בְּשַׂר עָרְלָתוֹ`: `OLV` dropped *the flesh of*, unlike `17:11, 23, 24, 25`. Restored verbatim consistency with `17:11, 24` and `OAV`. | Any uncircumcised male **whose foreskin is not circumcised**—that person shall be cut off from his people; my covenant he has broken.” | Any uncircumcised male **who is not circumcised in the flesh of his foreskin**—that person shall be cut off from his people; my covenant he has broken.” |
| 9 | `GEN 17:20` | `OLV` | Awkward adverb stacking | `וְהִרְבֵּיתִי אֹתוֹ בִּמְאֹד מְאֹד` (H3966 bis): removes clumsy reversed pair *vastly and abundantly* and harmonizes with `17:2`. | I will make him fruitful and multiply him **vastly and abundantly**. | I will make him fruitful and multiply him **exceedingly**. |
| 10 | `GEN 17:27` | `OLV` | Intra-chapter lexical drift | `וּמִקְנַת־כֶּסֶף` (`כֶּסֶף`, H3701): completes standardization of `OLV` to *silver* across all 4 occurrences (`17:12, 13, 23, 27`). | and all the men of his house—those born in the house and those bought with **money** from a foreigner—were circumcised with him. | and all the men of his house—those born in the house and those bought with **silver** from a foreigner—were circumcised with him. |
| 11 | `GEN 18:19` | `OLV` | Syntactic subject ambiguity | `כִּי יְדַעְתִּיו לְמַעַן אֲשֶׁר יְצַוֶּה אֶת־בָּנָיו`: *chosen him, to command* could attach to Yahweh (*I*) rather than Abraham (`יְצַוֶּה`, 3ms). Clarified explicitly to *so that he will command*, matching `OAV` and `ODV`. | For I have chosen him**, to command** his sons and his house after him to hold to Yahweh’s way—practicing righteousness and justice—so that Yahweh may bring upon Abraham all that he has spoken concerning him.” | For I have chosen him **so that he will command** his sons and his house after him to hold to Yahweh’s way—practicing righteousness and justice—so that Yahweh may bring upon Abraham all that he has spoken concerning him.” |

---

## 3. Notable Stage 1 Flags Retained Untouched (Pass 2B / WLC Confirmed)

- **`GEN 12:1` (`OLV`):** *Go your way* — Pass 2B original rendering reflecting the ethical dative `לֶךְ־לְךָ`; retained to avoid commercial flattening.
- **`GEN 12:2` (`OLV`):** *I will shape you into a great nation* — avoids repeating *make … make* inside the same sentence and preserves Pass 2B originality (echoes `17:6`).
- **`GEN 12:5` (`OLV`/`ODV`), `12:6` (`ODV`), `12:12` (`ODV`):** Confirmed intentional literary cadence (`אַרְצָה כְּנָעַן`) or documented dynamic explicitations (`נֶפֶשׁ`, `מָקוֹם`, `הָרַג`).
- **`GEN 12:8` (`ODV`):** *worshiped Yahweh, calling on Yahweh’s name* — maintains exact 2× `Yahweh` parity with WLC `H3068`.
- **`GEN 13:1` (`OLV`):** *ascended from Egypt* — deliberate directional reversal of `12:10` (`יָרַד` / `עָלָה`).
- **`GEN 13:13` (`OLV`):** *deeply wicked* — idiomatic English for moral evil (`רָעִים ... מְאֹד`); now free of awkward echo after fixing `13:2`.
- **`GEN 14:20` (`OLV`), `14:24` (`ODV`):** Clear subject disambiguation (`Abram`, cf. Heb 7:2, 4) and natural dynamic oath phrasing.
- **`GEN 15:6` (`OAV`/`OLV`/`ODV`):** **Hard-locked verbatim** — untouched.
- **`GEN 15:10` (`OLV`):** *cut them in two down the middle* — faithfully reflects both Hebrew elements (`וַיְבַתֵּר ... בַּתָּוֶךְ`).
- **`GEN 15:17–18` (`OLV`):** *pouring smoke* and *the great Euphrates* — vivid literary originality / smooth trimming without distortion.
- **`GEN 16:2–3, 9, 12–14`:** All flagged nuances verified directly in WLC and `exegetical_note` (dual `יָדֶיהָ` = *hands*; `בָּנָה`/`בֵּן` pun; secondary-wife legal context; `פֶּרֶא אָדָם` dynamic unpack *fierce and free*; `אַחֲרֵי רֹאִי` *—and lived!*).
- **`GEN 18:3` (`OLV`/`ODV`):** *My lord* — documented *qodesh/ḥol* crux (OSHB `H113`).
- **`GEN 18:24, 28` (`OLV`):** *fifty righteous* — acceptable substantive adjective in formal literary register matching bare Hebrew `חֲמִשִּׁים צַדִּיקִם`.

---

## 4. Verification & Hard-Lock Matrix

| Check | Requirement | Actual | Status |
|---|---|---|---|
| `audit_ot_chapter` (`GEN 12`) | 0 errors, 0 warnings | `0 errors, 0 warnings` | PASS |
| `audit_ot_chapter` (`GEN 13`) | 0 errors, 0 warnings | `0 errors, 0 warnings` | PASS |
| `audit_ot_chapter` (`GEN 14`) | 0 errors, 0 warnings | `0 errors, 0 warnings` | PASS |
| `audit_ot_chapter` (`GEN 15`) | 0 errors, 0 warnings | `0 errors, 0 warnings` | PASS |
| `audit_ot_chapter` (`GEN 16`) | 0 errors, 0 warnings | `0 errors, 0 warnings` | PASS |
| `audit_ot_chapter` (`GEN 17`) | 0 errors, 0 warnings | `0 errors, 0 warnings` | PASS |
| `audit_ot_chapter` (`GEN 18`) | 0 errors, 0 warnings | `0 errors, 0 warnings` | PASS |
| Tetragrammaton (`WLC`: 38 `H3068` + 2 `H3069` = 40) | `OAV` 40 / `OLV` 40 / `ODV` 41 | `OAV` **40** / `OLV` **40** / `ODV` **41** | PASS |
| Compound `אֲדֹנָי יְהוִה` (`15:2, 8`) | `Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh` | Verified exact on `15:2` and `15:8` | PASS |
| `GEN 15:6` verbatim lock | Untouched | `OAV`: *And he believed in YHWH, and he reckoned [credited] it to him [as] righteousness.*<br>`OLV`: *And he believed Yahweh, and he credited it to him as righteousness.*<br>`ODV`: *Abram believed Yahweh, and Yahweh credited it to him as righteousness.* | PASS |
| `is_poetry: true` | Strictly `14:19–20` | `['14:19', '14:20']` | PASS |
| *Ketiv/Qere* notes (`13:3, 14:2, 14:8`) | Present & *Qere* followed | Verified `True` on all 3 | PASS |
| *Puncta extraordinaria* note (`18:9`) | Present | Verified `True` | PASS |
| All-caps `LORD` (all tiers) | 0 | `0` | PASS |
| Single `[...]` in `OLV`/`ODV` | 0 | `0` | PASS |
| Straight ASCII quotes (`'`/`"`) | 0 | `0` | PASS |
| Chapter-level double curly quote balance | 100% balanced | `0` mismatches | PASS |
| Stray markdown italics in `exegetical_note` | 0 | `0` | PASS |
| `shall` in `ODV` | 0 | `0` | PASS |

*Note: Single curly quote inner-quotation pairs (`12:12`, `12:19`, `14:23`, `18:13`) were individually confirmed properly opened and closed across all three tiers.*
