# Wave 3 Pass 3 — Two-Stage Blind Back-Translation Audit: Genesis 26–30

**Corpus:** `GEN 26–30` (5 chapters, 181 verses)  
**Files Audited:** `json/ot/GEN/ch_26.json` – `ch_30.json`  
**Base Witness Verified Against (Stage 2 only):** WLC / OSHB (`data/ot/GEN/ch_26.json` – `ch_30.json`), Swete LXX, `CHARTER.md` v2.0 §5, `data/ot/glossary_pentateuch.json`  
**Audit Date:** 2026-12-28  

---

## Executive Summary

- **Protocol:** Strict Two-Stage Blind Back-Translation Audit.
  - **Stage 1 (Blind):** Extracted strictly `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) for all 181 verses without reading `data/ot/`, `analytical` (`OAV`), or `exegetical_note`. Executed full close reading plus mechanical regex check exclusively on `OLV`/`ODV`. Logged 100 English/collocation/consistency/ambiguity flags across the 5 chapters.
  - **Stage 2 (WLC & Governance Verification):** Inspected every flagged verse against raw WLC Hebrew, OSHB morphology, Swete LXX, `OAV`, `exegetical_note`, `CHARTER.md` v2.0 §5, and `glossary_pentateuch.json`. Separated genuine source/English defects from intentional, WLC-supported or note-documented renderings.
- **Total Surgical Edits Applied:** **16 surgical edits across 15 verses** (`GEN 26`: 5 edits / 5 verses; `GEN 27`: 3 edits / 3 verses; `GEN 28`: 2 edits / 1 verse; `GEN 29`: 2 edits / 2 verses; `GEN 30`: 4 edits / 4 verses).
- **Zero Churn / Pass 2A & 2B Preserved:** Untouched all Pass 2A note fixes (`28:3`, `30:42`), Ketiv/Qere locks (`27:3`, `27:29`, `30:11`), poetic lineation (`27:27–29`, `27:39–40`), and clean-room originality gains from Pass 2B.
- **Verification Outcome:** `audit_ot_chapter` passed with **0 errors, 0 warnings** across all 5 chapters; **100% hard-lock compliance**.

---

## Itemized Surgical Edits (16 Edits Across 15 Verses)

| # | Ref | Tier | Before | After | Category | WLC / Governance Rationale |
|---:|-----|------|--------|-------|----------|----------------------------|
| 1 | `GEN 26:2` | `ODV` | `live in the land I tell you to stay in.` | `live in the land I tell you about.` | Awkward English / Redundancy | Removes clunky trailing `live … to stay in` while preserving `אָמַר` (`H559`, *tell/speak*, not *show*). |
| 2 | `GEN 26:7` | `ODV` | `might kill me to get Rebekah,` | `might kill me because of Rebekah,` | Ungrounded Narrowing | WLC reads `עַל־רִבְקָה` (*on account of / because of Rebekah*, `H5921`); `to get Rebekah` narrows motive beyond the Hebrew text. |
| 3 | `GEN 26:20` | `ODV` | `got into a dispute with Isaac’s men,` | `got into a dispute with Isaac’s herders,` | Lexical Echo / Precision | WLC repeats `רֹעֵי` (`H7473`) identically: `רֹעֵי גְרָר עִם־רֹעֵי יִצְחָק`. Aligns `ODV` second noun cleanly with `herders from Gerar`. |
| 4 | `GEN 26:27` | `OLV` | `seeing that you hate me and have sent me away from you?` | `seeing that you hated me and sent me away from you?` | Tense Alignment | WLC `שְׂנֵאתֶם … וַתְּשַׁלְּחוּנִי` (Qatal + *wayyiqtol*, LXX aorist `ἐμισήσατέ … ἀπεστείλατε`). Removes awkward present/present-perfect mix and matches `OAV` (`hated … sent`). |
| 5 | `GEN 26:29` | `ODV` | `promising you will not harm us,` | `that you will not harm us,` | Misattached Participle / Ambiguity | In `26:28–29`, `promising` dangled off `Let us … strike a covenant with you`, falsely implying Abimelech was promising Isaac would not harm him. WLC `אִם־תַּעֲשֵׂה עִמָּנוּ רָעָה` is the covenant stipulation imposed on Isaac. |
| 6 | `GEN 27:22` | `ODV` | `who felt him and muttered, “The voice` | `who felt him and said, “The voice` | Ungrounded Tone Narrowing | WLC is plain `וַיֹּאמֶר` (`H559`, *and he said*). Isaac speaks aloud after touching Jacob’s hands; `muttered` adds ungrounded delivery bias. |
| 7 | `GEN 27:37` | `ODV` | `made all his relatives his servants,` | `made all his brothers his servants,` | Internal Motif Consistency | WLC `וְאֶת־כָּל־אֶחָיו` directly echoes `לְאַחֶיךָ` (`your brothers`) in `27:29` where `ODV` uses `brothers`. Restores exact echo. |
| 8 | `GEN 27:41` | `ODV` | `he muttered to himself,` | `he said to himself,` | Ungrounded / Contradictory Narrowing | WLC is `וַיֹּאמֶר עֵשָׂו בְּלִבּוֹ` (*said in his heart*, `H559` + `H3820`). `muttered` implies audible speech contradicting `בְּלִבּוֹ`. |
| 9 | `GEN 28:18` | `OLV` | `took the stone that he had set under his head,` | `took the stone that he had set at his head,` | Internal Lexical Consistency | Harmonizes exact repeated Hebrew `מְרַאֲשֹׁתָיו` (`H4763`) with `28:11 OLV` (`put it at his head`), `OAV` (`at his head-place`), and Swete LXX (`πρὸς κεφαλῆς αὐτοῦ`). |
| 10 | `GEN 28:18` | `ODV` | `lifted the stone from beneath his head,` | `took the stone he had rested his head against,` | Internal Lexical Consistency | Harmonizes `מְרַאֲשֹׁתָיו` (`H4763`) with `28:11 ODV` (`rested his head against it`), eliminating the *against* vs. *beneath* contradiction. |
| 11 | `GEN 29:10` | `ODV` | `the daughter of his uncle Laban, his mother’s brother—` | `the daughter of Laban, his mother’s brother—` | English Redundancy | Eliminates tautological English doubling (`uncle … mother’s brother`) while preserving the matriarchal link to Rebekah (`אֲחִי אִמּוֹ`). |
| 12 | `GEN 29:13` | `ODV` | `heard word of his nephew Jacob—his sister’s son—he raced` | `heard word of Jacob, his sister’s son, he raced` | English Redundancy | Eliminates tautological English doubling (`nephew … sister’s son`) while mirroring the kinship cadence of `29:10` (`בֶּן־אֲחֹתוֹ`). |
| 13 | `GEN 30:13` | `ODV` | `“How fortunate and happy I am! Women will surely call me blessed.”` | `“How happy I am! Women will surely call me happy.”` | Wordplay & Doublet Blur | Removes ungrounded doublet `fortunate and happy` (which blurred Gad’s *fortune* etymology in `30:11`) and restores the exact Hebrew `אשר` pun (`בְּאָשְׁרִי כִּי אִשְּׁרוּנִי`, `H837` + `H833b`), keeping `blessed` distinct for `בָּרַךְ`. |
| 14 | `GEN 30:28` | `OLV` | `“Name your wages to me, and I will pay them.”` | `“Name your wages for me, and I will pay them.”` | Awkward Collocation | Smooths awkward English `Name your wages to me` while still reflecting `עָלַי` (*upon me / for me to pay*). |
| 15 | `GEN 30:33` | `OLV` | `when you come to inspect my wages before you:` | `when you come to inspect my wages set before you:` | Awkward Redundancy | Smooths clunky `you … before you` phrasing while faithfully representing WLC `לְפָנֶיךָ`. |
| 16 | `GEN 30:39` | `OLV` | `So the flocks mated in front of the rods,` | `So the flocks bred in front of the rods,` | Internal Verb Consistency | Restores uniform `OLV` rendering across all 4× occurrences of `יָחַם` (`H3179`) in `30:38, 39, 41` (`bred / bred / breeding / breed`), while `ODV` consistently uses `mated / mate`. |

---

## Notable Stage 1 Blind Flags Verified As-Is (No Edit Applied)

To confirm zero over-editing and strict WLC fidelity, the following Stage 1 flags were verified and intentionally preserved:

- **`26:5` (`laws` vs. `instructions`):** `תוֹרֹתָי` (`H8451`) is transparently cross-referenced in `exegetical_note` (`my instructions/laws`); both registers are appropriate.
- **`26:22 ODV` (`At last`):** Conveys the relieved force of `עַתָּה` after two contested wells (`Esek` and `Sitnah`).
- **`26:26 ODV` (`royal adviser`):** Supported by ANE court title `מֵרֵעֵהוּ` (`H4828`, *the king’s friend / privy counselor*) as documented in the note.
- **`26:29` quote punctuation:** Nested quote `‘…’` closes cleanly after `in peace.` while `You are now the blessed of Yahweh.` remains inside the outer speech quote `“…”`, matching WLC discourse structure.
- **`27:17 ODV` (`freshly baked bread`):** Supported by narrative immediacy (`הַלֶּחֶם אֲשֶׁר עָשָׂתָה`, explicitly framed as freshly baked in the note).
- **`27:23` (`so he blessed him`):** Intentional Hebrew proleptic summary (`וַיְבָרְכֵהוּ`) explained in `exegetical_note`.
- **`27:29 OLV` (`Cursed be those … blessed be those`):** Faithfully renders plural active participles + distributive singular passive participles (`אֹרְרֶיךָ אָרוּר וּמְבָרֲכֶיךָ בָּרוּךְ`) per note; lowercase `lord` (`גְּבִיר`, `H1376`) is correctly human master, not YHWH.
- **`27:33 ODV` (`gasped`):** Warranted by preceding `וַיֶּחֱרַד חֲרָדָה גְּדֹלָה עַד־מְאֹד` (*trembled uncontrollably*).
- **`28:3` (Pass 2A lock):** Preserved untouched (both text and `exegetical_note`).
- **`28:5 ODV` (`the Aramean son of Bethuel`):** Grammatically legitimate attachment of `הָאֲרַמִּי` (`H761`), documented in note.
- **`28:9 ODV` (`Ishmael’s family`):** Smart chronological clarification (`25:17, 26`) documented in note.
- **`28:17` (`awesome`):** Paired with `Filled with awe` / `Overwhelmed with awe`, anchoring the authentic `נּוֹרָא` dread-inspiring sense.
- **`28:22` (3rd → 2nd person pronoun shift):** Authentic WLC shift (`בֵּית אֱלֹהִים … תִּתֶּן־לִי … לָךְ`).
- **`29:1 ODV` (`With renewed energy`):** Accurate idiomatic unpacking of `וַיִּשָּׂא יַעֲקֹב רַגְלָיו` (*lifted up his feet*).
- **`29:27 ODV` (`we will give`):** Reflects documented alternative Qal cohortative 1cp vocalization of `וְנִתְּנָה` (noted alongside WLC Niphal 3fs in `OAV`/`OLV`).
- **`29:34` (`was called` / `was named`):** Reflects WLC 3ms impersonal `קָרָא` vs. 3fs `קָרְאָה` in vv. 32, 33, 35.
- **`30:4, 9 ODV` (`secondary wife`):** Warranted contextual gloss for surrogate `לְאִשָּׁה` (documented in `30:4` note).
- **`30:11` (Qere lock):** `בָּא גָד` (*Good fortune has come/arrived!*) preserved untouched across all tiers.
- **`30:16 ODV` (`fair and square`):** Idiomatic dynamic rendering of emphatic infinitive absolute `שָׂכֹר שְׂכַרְתִּיךָ`.
- **`30:32 ODV` (`Any born with those markings from now on`):** Aligns with the verse’s `exegetical_note` explaining the separation upfront (`30:35`) vs. future wage claim.
- **`30:37 OLV` (`white stripes … white wood`):** Deliberately echoes WLC `לְבָנוֹת … הַלָּבָן` paronomasia on **Laban**.
- **`30:42` (Pass 2A lock):** Preserved untouched (both text and `exegetical_note`).

---

## Hard-Lock & `audit_ot_chapter` Verification

| Check | Result | Status |
|-------|--------|--------|
| `audit_ot_chapter` — `GEN 26` | `0 errors, 0 warnings` | PASS |
| `audit_ot_chapter` — `GEN 27` | `0 errors, 0 warnings` | PASS |
| `audit_ot_chapter` — `GEN 28` | `0 errors, 0 warnings` | PASS |
| `audit_ot_chapter` — `GEN 29` | `0 errors, 0 warnings` | PASS |
| `audit_ot_chapter` — `GEN 30` | `0 errors, 0 warnings` | PASS |
| `H3068` (`יהוה`) count alignment | WLC=`21`, `OAV` `YHWH`=`21`, `OLV` `Yahweh`=`21`, `ODV` `Yahweh`=`21` | PASS |
| All-caps `LORD` in main text | `0` | PASS |
| Single `[...]` in `OLV` / `ODV` | `0` | PASS |
| Straight ASCII quotes (`'`/`"`) in main text | `0` | PASS |
| Unbalanced chapter curly double quotes | `0` | PASS |
| Stray markdown italics in `exegetical_note` | `0` | PASS |
| `shall` in `ODV` | `0` | PASS |
| `is_poetry: true` with `\n` lineation | Strictly `27:27, 27:28, 27:29, 27:39, 27:40` (all 3 tiers) | PASS |
| Ketiv/Qere locks (`27:3, 27:29, 30:11`) | Untouched; primary tiers follow Masoretic *Qere* | PASS |
| Pass 2A note locks (`28:3, 30:42`) | Untouched | PASS |
