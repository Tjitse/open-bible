# Pass 2A Audit Report — Jeremiah (`JER`) Chapters 25–28

- **Scope:** `json/ot/JER/ch_25.json` – `ch_28.json` (`101` verses: `9` poetry [`25:30–38`] / `92` prose)
- **Charter:** `CHARTER.md` (v2.0) — `auditor_model: ""` preserved on all 4 chapters
- **Sources Verified Against:**
  - MT/WLC XML corpus: `sources\morphhb\wlc\*.xml` (`Jer.xml` + all 39 OT books for Strong’s counts without Ketiv/Qere double counting)
  - BDB Lexicon XML: `sources\HebrewLexicon\BrownDriverBriggs.xml` (`mod=` homonym verification)
  - Swete LXX CSV (tab-delimited, reconstructed via word-ID offsets): `sources\LXX-Swete-1930\00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv` (`Jer.25:1–13`, `Jer.32:1–24`, `Jer.33:1–24`, `Jer.34:1–18`, `Jer.35:1–17`)
  - SR-GNT NT source: `sources\SR\SR.tsv`
  - Project locks: `brief_JER.md` & `glossary_major_prophets.json`

---

## 1. Quantitative & Mechanical Verification Summary

| Check | Expected | Verified | Status |
|---|---|---|---|
| Verses (`ch 25 / 26 / 27 / 28`) | `38 / 24 / 22 / 17` (`101`) | `38 / 24 / 22 / 17` (`101`) | PASS |
| Poetry / Prose split | `9` poetry (`25:30–38`) / `92` prose | `9 / 0 / 0 / 0 = 9` poetry; `29 / 24 / 22 / 17 = 92` prose | PASS |
| Divine Name (`H3068`) | `73 / 73 / 73` (`H3069=0`, `H3050=0`, `H136=0`) | `OAV YHWH=73`, `OLV Yahweh=73`, `ODV Yahweh=73`; `0` `LORD` | PASS |
| `H430` (`אֱלֹהִים`) | `9` | `9` | PASS |
| `H6635` (`צְבָאוֹת`) parity | `of hosts` (`OAV`/`OLV`), `of armies` (`ODV`) | `12/12` (`25:8, 27, 28, 29, 32; 26:18; 27:4, 18, 19, 21; 28:2, 14`) match `JER 1–24` | PASS |
| Ketiv/Qere pairs | `5` vv / `5` pairs (`25:7, 25:13, 26:6, 26:18, 28:1`) | `5/5` follow Qere in tiers & record K/Q | PASS |
| Typography & Charter Gates | `0` ASCII quotes, balanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` stray markdown italics, exact `\n` parity | `0` violations across all 4 chapters (chapter-level double quotes: `ch25 6/6`, `ch26 6/6`, `ch27 4/4`, `ch28 5/5` in all 3 tiers; extra `’` confirmed as possessives `oppressor’s`, `Yahweh’s`, `son’s`) | PASS |
| Word ratio (`0.85 <= ratio <= 4.20`) | All `101` vv × 3 tiers | `0` alerts | PASS |
| `auditor_model` | `""` on all 4 chapters | `""` on `ch 25–28` | PASS |

---

## 2. Core Exegetical, Text-Critical & Lexical Checks

- **Hebrew / OSHB Morphology (`101` vv):** Every verse checked line-by-line against `Jer.xml` tokens and decoded OSHB morphology. No main-text (`OAV`/`OLV`/`ODV`) errors found. Noted minor OSHB tag quirk at `25:27` (`בֵּינֵי/כֶם` tagged `Sp2ms` for 2mp; tiers rightly render 2mp).
- **Cruces Verified:**
  - **`25:11–12` (70 years):** Accurate rendering & historical/canonical horizon; Swete `Jer.25:11–12` omissions verified.
  - **`25:26` (`שֵׁשַׁךְ`):** Atbash cipher verified (`ב2↔ש21`, `ל12↔כ11`, parallel `לֵב קָמָי` in `51:1`); `2×` OT (`25:26; 51:41`); Swete `Jer.32:12` reads `ἀπὸ ἀπηλιώτου` and omits the Sheshach clause.
  - **`25:38` (`חֲרוֹן הַיּוֹנָה`):** Qal fem. part. `יָנָה` (`H3238`, `19×` OT, `4×` Jer; cf. `46:16; 50:16` `חֶרֶב הַיּוֹנָה`); Swete `Jer.32:24` `ἀπὸ προσώπου τῆς μαχαίρας τῆς μεγάλης` verified exact.
  - **`26:18` (`Mic 3:12`):** Exact textual comparison confirmed (`לָכֵן בִּגְלַלְכֶם` dropped; `עִיִּין` → `עִיִּים`); Strong’s numerals swapped in note (fixed below: Ketiv `מיכיה` = `H4320`, Qere `מִיכָה` = `H4318`).
  - **`27:1` (*Jehoiakim*):** All 3 tiers faithfully retain MT `יְהוֹיָקִם` (`Jehoiakim`) and document the chronological crux, `יֹאושִׁיָּהוּ` plene spelling, and complete absence of `MT 27:1` in Swete `Jer.34`.
  - **`28:13` (2ms vs. LXX 1cs):** MT `וְעָשִׂיתָ` (2ms weqatal) faithfully rendered across all 3 tiers; Swete `Jer.35:13` `καὶ ποιήσω ἀντ᾽ αὐτῶν κλοιοὺς σιδηροῦς` (1cs) verified exact.
- **BDB Roman-Numeral Homonyms (`BrownDriverBriggs.xml`):** Every Roman-numeral entry verified directly against `mod=` attributes — including confirming `אָמוֹן III` (`a.dy.ao`, king of Judah vs. `I` Egyptian god `a.dv.ac`), `רַע II` (`t.dq.ad`, n.m. calamity), `בּוּז III` (`b.aq.ad`), `זִמְרִי II` (`g.bs.ae`), `הָלַל II` (`e.bp.aa`), `חָלַל III` (`h.ct.aa`), `נָוֶה I` (`n.bx.ab`), `עָנָה IV` (`p.dw.aa`), `חָרַשׁ I` (`h.gk.aa`), `יָעַר I` (`j.cl.ab`), `חָלָה II` (`h.co.aa`), `שָׁפָן II` (`v.fj.ac`), `כֹּחַ II` (`k.bd.ab`), `עָנַן II` (`p.dz.aa`), `יֶתֶר I` (`j.ef.ac`), and `חֹר II` (`h.gh.ab`). One nuance refined at `25:30` (`נָוֶה II` is adj. *dwelling, abiding*, `n.bx.ad`).
- **WLC Counts & Hapax Legomena (39-book XML):** Every `X× OT` / `X× in Jeremiah` / `hapax` claim verified directly against WLC XML (`H7224=1`, `H526=17/2`, `H7455=19/11`, `H7347=5/1`, `H1607=9/4`, `H6154a=6/3`, `H5780=8/1`, `H6721=22/3`, `H1719a=10/2`, `H8485=5/1`, `H938=3/1`, `H7112+H6285=3/3`, `H6152b=4/1`, `H2174b=1/1`, `H4074=16/3`, `H8347=2/2`, `H7937=19/5`, `H7006=1`, `H7580=20/5`, `H4583=17/5`, `H1959=7/5`, `H7588=18/4`, `H5591a=8/3`, `H3411=28/4`, `H1828=6/4`, `H117=27/5`, `H6428=4/2`, `H8600=1`, `H4498=8/3`, `H6413=28/2`, `H6818=21/4`, `H3215=5/1`, `H4830=10/3`, `H1826a=29/8`, `H4999=12/3`, `H5520=4/1`, `H3238=19/4`, `H4468=9/1`, `H1639=22/2`, `H4183=2/1`, `H5856=4/1`, `H494=7/3`, `H5907=7/2`, `H296=20/16`, `H4147=11/4`, `H4133=12/5`, `H3474=26/2`, `H7080=21/2`, `H6049b=10/1`, `H3786=1`, `H4120=20/1`, `H4350=24/3`, `H3204=7/4`, `H2715=13/2`, `H5809=3/1`, `H1546=15/5`, `H543=30/2`, `H5627=8/2`). Exceptions fixed below (`H8322` Qere nuance; `H5867a` K/Q double count).
- **Swete LXX CSV (`Jer.25, 32–35`):** Every single Greek quotation and omission verified directly against `00-Swete_versification.csv` + `01-Swete_word_with_punctuations.csv`. Confirmed genuine absences of `MT 25:14` (`Jer.25:14` = Elam superscription) and `MT 27:1, 7, 13, 21` in `Jer.34`. Two word-count slips fixed below (`27:14`, `27:22`).
- **NT Citations (`SR.tsv`):** Verified exact across all 7 cited verses: `Rev 18:22–23` (`25:10`), `Rev 14:10; 16:19` (`25:15`), `1 Pet 4:17` (`25:29`), `Matt 26:61; Acts 6:14` (`26:11`).
- **WLC Structural Tags (`petuchah`/`setumah`/`paseq`/`n=`):** Verified exact against `Jer.xml` (`Jer 24:10` `x-pe`; `25:3, 25, 26`, `26:2, 8, 10, 15, 18`, `27:18`, `28:1, 3, 11, 14` `x-paseq`; `25:7, 14, 31`, `26:6, 10, 15`, `27:20` closing `x-samekh`; `25:38`, `26:24`, `27:18, 22`, `28:11, 17` closing `x-pe`; `27:20` & `28:3` `n="1"`; `28:11` `n="p"` on `מֵ/עַ֕ל`). Fixed misstated mid-verse `x-samekh` at `25:27–28`.

---

## 3. Itemized Surgical Edits Applied (`14` Edits — `exegetical_note` Only)

No errors were found in the main-text translation tiers (`OAV`/`OLV`/`ODV`) across all `101` verses. All `14` surgical edits fix source-verified factual, count, Strong’s, BDB, Masoretic-tag, or editorial imprecisions inside `exegetical_note` (`ch_28.json` required `0` edits):

| # | Ref | Field | Edit Made & Source Basis |
|---:|---|---|---|
| 1 | `JER 25:9` | `exegetical_note` | `rare שְׁרֵקָה (H8322, 8× OT, 6× in Jeremiah, ‘hissing’)` → **`rare שְׁרֵקָה (H8322, 7× OT regular, 5× in Jeremiah; 8× / 6× counting Qere שְׁרִיקוֹת at 18:16 [Ketiv שרוקת H8292], ‘hissing’)`** (WLC 39-book XML). |
| 2 | `JER 25:18` | `exegetical_note` | `rare שְׁרֵקָה H8322 [8× OT, 6× in Jeremiah]` → **`rare שְׁרֵקָה H8322 [7× OT regular, 5× in Jeremiah; 8× / 6× counting Qere שְׁרִיקוֹת at 18:16]`** (WLC 39-book XML). |
| 3 | `JER 25:25` | `exegetical_note` | `עֵילָם I H5867a, 18× OT, 9× in Jeremiah` → **`עֵילָם I H5867a, 17× OT, 8× in Jeremiah [counting K/Q עולם/עֵילָם at 49:36 once]`** (eliminates K/Q double-count in `Jer 49:36`). |
| 4 | `JER 25:27` | `exegetical_note` | `Closes before a Masoretic setumah with a staccato chain of five verbs` → **`Contains an internal mid-verse Masoretic setumah immediately after אֲלֵיהֶם (before כֹּה־אָמַר), and presents a staccato chain of five verbs`** (`Jer.xml` places `x-samekh` mid-verse after `אֲלֵי/הֶ֡ם`). |
| 5 | `JER 25:28` | `exegetical_note` | `Preceded by a Masoretic setumah, anticipates` → **`Anticipates`** (`25:27` ends with `x-sof-pasuq` only). |
| 6 | `JER 25:30` | `exegetical_note` | `distinct from נָוֶה II H5116b ‘dwelling’` → **`distinct from adj. נָוֶה II H5116b ‘dwelling, abiding’`** (BDB `n.bx.ad`). |
| 7 | `JER 26:18` | `exegetical_note` | `Ketiv מיכיה (longer spelling ‘Micaiah’) vs. Qere מִיכָה (‘Micah’, H4320, followed in main tiers)` → **`Ketiv מיכיה (H4320, longer spelling ‘Micaiah’) vs. Qere מִיכָה (‘Micah’, H4318, followed in main tiers)`** (verified `Jer.xml` lemma attributes). |
| 8 | `JER 26:20` | `exegetical_note` | `attested solely in Jer 26:20–23)` → **`attested solely in Jer 26:20–23; OSHB tags v. 20 as H223b and vv. 21, 23 as H223a)`** (OSHB tagging precision). |
| 9 | `JER 27:1` | `exegetical_note` | `replaces the longer יִרְמְיָהוּ used throughout ch. 1–26` → **`replaces the longer יִרְמְיָהוּ across ch. 27–28 (and once in 29:1, alongside three long forms in 29:27, 29, 30)`** (verified `Jer.xml` ch. 27–29). |
| 10 | `JER 27:6` | `exegetical_note` | `(with nun, ch. 27–29)` → **`(with nun, ch. 27–29, except 29:21 which reverts to resh; note shorter נְבֻכַדְנֶאצַּר in 28:11, 14)`** (verified `Jer.xml` ch. 27–29). |
| 11 | `JER 27:14` | `exegetical_note` | `preserves only the closing six words—ὅτι ἄδικα αὐτοὶ προφητεύουσιν ὑμῖν` → **`five words`** (Swete `Jer.34:11` word count). |
| 12 | `JER 27:18` | `exegetical_note` | `(pointed like imperative/qatal rather than infinitive construct בֹּא)` → **`(pointed like 2mp imperative בֹּאוּ [missing dagesh in beth] rather than infinitive construct בֹּא)`** (Hebrew vocalization precision: 3cp qatal is `בָּאוּ`). |
| 13 | `JER 27:19` | `exegetical_note` | `(the two twin pillars Jachin and Boaz, 1 Kgs 7:15–22)` → **`(the twin pillars Jachin and Boaz, 1 Kgs 7:15–22)`** (removes tautology). |
| 14 | `JER 27:22` | `exegetical_note` | `only the stark four-word sentence of judgment—εἰς Βαβυλῶνα εἰσελεύσεται, λέγει Κύριος` → **`five-word sentence`** (Swete `Jer.34:18` word count). |

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)`:**
  - `Ch 25: errors=0, warnings=0 | vv=38 (poet=9, prose=29) | auditor_model=''`
  - `Ch 26: errors=0, warnings=0 | vv=24 (poet=0, prose=24) | auditor_model=''`
  - `Ch 27: errors=0, warnings=0 | vv=22 (poet=0, prose=22) | auditor_model=''`
  - `Ch 28: errors=0, warnings=0 | vv=17 (poet=0, prose=17) | auditor_model=''`
  - `TOTALS: vv=101 (poet=9, prose=92) | H3068=73 H3069=0 H3050=0 H136=0 H430=9 | OAV=73 OLV=73 ODV=73 | K/Q=5v/5p`
- **`verify_major_prophets.py JER` (filtered to `ch 25..28`):** Only the 4 expected `[ERR] JER 25–28: missing auditor_model` notices; zero other errors or warnings.
