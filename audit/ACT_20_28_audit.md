# Pass 2 Adversarial Fidelity & Clean-Room Audit Log — Acts 20–28 (`ACT`)

- **Scope:** Acts of the Apostles chapters 20–28 (**9 chapters, 304 verses**)
- **Translator Draft:** `Gemini Neon (XHigh)` (`translations/nt/ACT/drafts/ch_20.json` – `ch_28.json`)
- **Auditor:** `Gemini Helium (High)`
- **Finalized Canonical Files:** `translations/nt/ACT/ch_20.json` – `ch_28.json`
- **Source Standards Checked:** `CHARTER.md`, `data/nt/glossary_synoptics_acts.json` (65 locked lemmas), `data/nt/ACT/ch_20.json` – `ch_28.json` (SR-GNT CC BY 4.0 + Robinson-Pierpont Byzantine Majority Text), and `pipeline/export_nt.py` (`audit_chapter`)
- **Final Gate Status:** **PASSED — 0 errors, 0 warnings, 0 extra violations** across all 304 verses; **107/107** automated crux/glossary/Rule 1 assertions passed.

---

## 1. Per-Chapter Audit Scorecard

| Chapter | Verses | `export_nt.audit_chapter` Errors | Warnings | Targeted Text/Note Edits | Stray Italic Spans Stripped |
|---------|--------|----------------------------------|----------|--------------------------|-----------------------------|
| ACT 20 | 38 | 0 | 0 | 14 | 0 |
| ACT 21 | 40 | 0 | 0 | 3 | 1 |
| ACT 22 | 30 | 0 | 0 | 4 | 5 |
| ACT 23 | 35 | 0 | 0 | 1 | 6 |
| ACT 24 | 27 | 0 | 0 | 1 | 10 |
| ACT 25 | 27 | 0 | 0 | 2 | 0 |
| ACT 26 | 32 | 0 | 0 | 10 | 0 |
| ACT 27 | 44 | 0 | 0 | 3 | 0 |
| ACT 28 | 31 | 0 | 0 | 6 | 0 |
| **Total** | **304** | **0** | **0** | **44** | **22** |

---

## 2. Hard Gate & Structural Verification

- **Verse counts & pericope coverage:** Exact match (`38 + 40 + 30 + 35 + 27 + 27 + 32 + 44 + 31 = 304` verses), all assigned valid `pericope_id` ranges.
- **Brackets:** Zero inline single `[...]` in `OLV`/`ODV`. Double brackets `[[ ... ]]` strictly wrap `ACT 24:7` (omitted in both SR-GNT and RP Byzantine) and `ACT 28:29` (`byzantine_only: true`) across all 3 tiers.
- **Quotes:** Zero straight ASCII quotes (`'` / `"`) in translation tiers or exegetical notes. All single (`‘ ’`) and double (`“ ”`) curly quotes are **100% balanced** across every chapter stream, including multi-verse nested quotations (`ACT 21:11`, `22:7–21`, `26:14–18`, `28:25–28`).
- **Ratios:** All verses within `0.65x–2.85x` English-to-Greek ratio gate (`ACT 24:7` exempted as `omitted_both`).
- **Unicode sigla & formatting:** All papyri (`𝔓⁴⁸`, `𝔓⁷⁴`) use Unicode superscripts; zero ASCII carets (`^`); all 22 stray markdown italic spans (`*...*`) stripped from `exegetical_note` while preserving authentic textual-criticism asterisks (`ℵ*`, `B*`, `C*`, `D*`, `E*`, `syrʰ*`, `syrʰ**`).
- **Metadata:** `"auditor_model": "Gemini Helium (High)"` added to all 9 finalized chapter JSONs.

---

## 3. Critical Textual Cruxes & Manuscript Lacuna Verification

### Major Text-Critical Cruxes Verified
- **`ACT 20:28`:** Preserves SR-GNT `τὴν ἐκκλησίαν τοῦ Θεοῦ, ἣν περιεποιήσατο διὰ τοῦ αἵματος τοῦ ἰδίου` (`of God` / `his own blood`) across all 3 tiers, with accurate three-way witness note (`ℵ B` `Θεοῦ` vs. `𝔓⁷⁴ A C* D E Ψ 33` `Κυρίου` vs. Byzantine `C³ 𝔐` conflation `κυρίου καὶ θεοῦ`) and balanced treatment of attributive vs. substantive `τοῦ ἰδίου`.
- **`ACT 22:4, 24:14, 24:22`:** Titular `ὁδός` capitalized as **`the Way`** / **`this Way`** across all 3 tiers.
- **`ACT 22:20`:** `μάρτυς` locked as **`witness`** across all 3 tiers (zero anachronistic `martyr`).
- **`ACT 24:7`:** `"byzantine_only": false`, `token_count: 0`, exact string `[[Verse omitted in the earliest Greek manuscripts and the Byzantine Majority Text; see note.]]` in all 3 tiers, with accurate Western/TR Greek (`6b`, `7`, `8a`), translation, and witness note.
- **`ACT 26:28`:** Preserves exact SR-GNT active infinitive `ποιῆσαι` (`to make [me] a Christian` / `make me a Christian` / `make a Christian out of me`) vs. Byzantine `γενέσθαι` across all 3 tiers.
- **`ACT 27` nautical Koine & cruxes:**
  - `27:14`: SR-GNT `Εὐρακύλων` (`Eurakylon [Northeaster]`) vs. Byzantine `Εὐροκλύδων`.
  - `27:16`: SR-GNT `Κλαῦδα` (`Clauda`) vs. `𝔓⁷⁴ B` `Καῦδα` vs. Byzantine `Κλαύδην`.
  - `27:37`: SR-GNT `διακόσιαι ἑβδομήκοντα ἕξ` (`276`) across all 3 tiers vs. `B`/Sahidic `76`.
  - `27:39`: SR-GNT `B*` `ἐκσῶσαι` (`bring-safely` / `bring the ship safely ashore` / `bring the ship safely in`) across all 3 tiers vs. Byzantine `ἐξῶσαι`.
- **`ACT 28:26–27` (Isa 6:9–10 LXX):** `is_poetry: true` on both verses, balanced nested curly quotes (`28:25` opens `‘`, `28:26` opens `“`, `28:27` closes `”`, `28:28` closes `’`), `OLV` freshly rewritten to eliminate ESV echoes.
- **`ACT 28:29`:** `"byzantine_only": true`, double-bracketed `[[ ... ]]` translation of exact Robinson-Pierpont Byzantine text across all 3 tiers, accurately noting omission by `𝔓⁷⁴, ℵ, A, B, E, Ψ, 048, 33, 81, 1175, 1739` and lacunae of `C` and `D`.

### Manuscript Lacunae Audited & Corrected
Verified actual Acts 20–28 extents:
- **`D` (Codex Bezae, 05):** Lacunose `21:2–10`, `21:16–18`, `22:10–20`, and ends permanently at `22:29`. Verified all citations clean.
- **`E` (Codex Laudianus, 08):** Lacunose `26:29–28:26`; resumes `28:27–31`. Verified all citations clean.
- **`𝔓⁴⁸` (PSI 1165):** Extant `23:11–17, 24–29`. Verified all citations clean.
- **`𝔓⁷⁴` (P. Bodmer XVII):** Continuous across all of Acts `20:1–28:31`. Verified all citations clean.
- **`C` (Codex Ephraemi Rescriptus, 04):** Extant `20:11–21:30`, `22:21–23:17`, **`24:16–26:18`**, `27:17–28:4`; **lacunose** `20:1–10`, `21:31–22:20`, `23:18–24:15`, **`26:19–27:16`**, `28:5–31`.
  - **MAJOR ERRORS CAUGHT & FIXED in `ACT 26`:** The draft inverted Codex C’s lacuna across `ACT 26:16–29` (falsely marking `C` lacunose at `26:16`, claiming it resumed at `26:19`, citing it at `26:22` and `26:24`, and claiming it broke off at `26:29`). **All five notes (`26:16, 26:19, 26:22, 26:24, 26:29`) were corrected** (including restoring `C*` as a supporting witness for `με` in `26:16` alongside `B, 614, 1739, Peshitta`).

---

## 4. Rule 1 (Narrative Historical Presents) & Locked Glossary Verification

### Rule 1 — Narrative Historical Presents
| Reference | Greek Token | `OAV` (Present Kept) | `OLV` (Past Tense) | Status |
|-----------|-------------|----------------------|--------------------|--------|
| `21:37` | `λέγει` | `says` | `said` | Verified |
| `22:2` | `φησίν` | `says` | `said` | Verified |
| `23:18` | `φησίν` | `says` | `said` | Verified |
| `25:5` | `φησίν` | `says he` | `he said` | Verified |
| `25:22` | `φησίν` | `says he` | `answered` | Verified |
| `25:24` | `φησιν` | `says` | `said` | Verified |
| `26:24` | `φησιν` | `says` | `exclaimed` | Verified |
| `26:25` | `φησίν` | `says he` | `replied` | Verified |

*(Non-narrative gnomic/direct-speech presents — `21:11` prophetic formula `Τάδε λέγει`, `23:8` ethnographic `λέγουσιν`, `24:14` quoted speech `λέγουσιν` — properly remain present tense.)*

### Locked Glossary Verification (Key Synoptics & Acts Lemmas)
- `ἱερόν` (11×: `21:26–30; 22:17; 24:6, 12, 18; 25:8; 26:21`): Strictly `temple-complex` / `temple courts` / `temple`; `ναός` occurs **0×** in ACT 20–28.
- `συνέδριον` (7×: `22:30; 23:1, 6, 15, 20, 28; 24:20`): Strictly `council [Sanhedrin]` / `Sanhedrin` / `high council`.
- `Φαρισαῖος` (7×) / `Σαδδουκαῖος` (3×): Locked across all 3 tiers (`23:6–9; 26:5`).
- `ἀρχιερεύς` (11×): Strictly singular `high priest` (`22:5; 23:2, 4, 5; 24:1`) vs. plural `chief priests` / `leading priests` (`22:30; 23:14; 25:2, 15; 26:10, 12`).
- `πρεσβύτερος` (5×: `20:17; 21:18; 23:14; 24:1; 25:15`): Locked as `elder` / `elders`.
- `ἀνάστασις` (5×: `23:6, 8; 24:15, 21; 26:23`): Locked as `resurrection`.
- `παρρησία` / `παρρησιάζομαι` (`26:26; 28:31`): Locked as `boldness` / `speak boldly`.
- `βασιλεία` (`20:25; 28:23, 31`): Preserves SR-GNT absolute `the kingdom` at `20:25` vs. `kingdom of God` at `28:23, 31`.
- `δεῖ` (`20:35; 23:11; 24:19; 25:10, 24; 26:9; 27:21, 24, 26`): Locked as `it-is-necessary` / `must` / `ought`.
- `ἀδελφοί` (13×):
  - Congregational mixed (`21:7, 17; 28:14, 15`): `brothers` (`OAV`) / **`brothers and sisters`** (`OLV` & `ODV`).
  - Male council / ethnic Jewish delegations (`22:1, 5; 23:1, 5, 6; 28:17, 21`): **`brothers`** (no `sisters`).
  - Singular vocative (`21:20; 22:13`): `brother` across all 3 tiers.

---

## 5. Itemized Changelog of All Edits (44 Targeted Edits)

### ACT 20 (14 edits)
- **`20:19` (`ODV`) — Byzantine Leak Fix:** Removed ungrounded `many` (`πολλῶν` absent from SR-GNT, Byzantine-only).
  - *Before:* `serving the Lord with genuine humility, through many tears and the severe trials that came upon me through the plots of the Jews.`
  - *After:* `serving the Lord with complete humility, with tears, and through the trials that befell me from the plots of the Jews.`
- **`20:20` (`OLV`) — Clean-Room Rewrite:** Removed ESV echo (`did not shrink from declaring to you anything that was profitable, and teaching you`).
  - *After:* `how I withheld nothing that would benefit you, declaring it to you and teaching you both in public and from house to house,`
- **`20:24` (`OLV`) — Clean-Room Rewrite:** Reworked ESV/NIV cadence echo.
  - *After:* `Yet I hold my own life as of no account to myself, provided that I complete my course and the service entrusted to me by the Lord Jesus—bearing solemn witness to the gospel of God’s grace.`
- **`20:25` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`none of you among whom I went about proclaiming the kingdom will see my face again`).
  - *After:* `And now, behold, I know that not one of you among whom I passed proclaiming the kingdom will behold my face again.`
- **`20:26` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`Therefore I declare to you this day that I am innocent of the blood of all`).
  - *After:* `Therefore I bear witness before you this day that my hands stand free of the blood of all,`
- **`20:27` (`OLV`) — Clean-Room Rewrite:** Replaced verbatim ESV (`for I did not shrink from declaring to you the whole counsel of God`).
  - *After:* `for I held back nothing from setting before you the entire purpose of God.`
- **`20:28` (`OLV`) — Clean-Room Rewrite:** Reworked ESV/NASB echo (`made you overseers, to shepherd the church of God, which he purchased with his own blood`).
  - *After:* `Guard yourselves carefully and the whole flock among which the Holy Spirit has placed you as overseers, to tend as shepherds the church of God, which he acquired by his own blood.`
- **`20:29` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`after my departure savage/fierce wolves will come in among you, not sparing the flock`).
  - *After:* `I know that once I depart, predatory wolves will break in among you and show no mercy to the flock;`
- **`20:30` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`from among your own selves men will arise speaking distorted/twisted things, to draw away the disciples`).
  - *After:* `and even out of your own number men will rise up uttering crooked teachings, so as to lure the disciples away behind them.`
- **`20:31` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`night and day, I did not cease to admonish every one of you with tears`).
  - *After:* `Stay vigilant, then, recalling how for three years, night and day, I never stopped warning each one with tears.`
- **`20:32` (`OLV`) — Clean-Room & SR-GNT Fidelity Rewrite:** Replaced verbatim ESV (`And now I commend you to God and to the word of his grace...`) and dropped ungrounded `you` (`ὑμῖν` absent from SR-GNT).
  - *After:* `And now I entrust you to God and to the message of his grace—powerful to build up and to bestow the inheritance among all who stand sanctified.`
- **`20:35` (`OLV`) — Clean-Room Rewrite:** Reworked near-verbatim ESV lead-in (`In everything I have shown you that by working hard... how he himself said`).
  - *After:* `In every respect I demonstrated to you that by laboring thus we must come alongside the weak, calling to mind the words of the Lord Jesus, for he himself declared, “It is more blessed to give than to receive.”’`
- **`20:36` (`ODV`) — Ungrounded Addition Fix:** Removed `on the shore` (absent from `20:36` Greek; imported from `21:5`).
  - *After:* `When Paul finished speaking, he knelt down with all of them and prayed.`
- **`20:38` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`grieving most of all over the word he had spoken, that they would never see his face again`).
  - *After:* `deeply pained above all by what he had spoken—that they were no longer to behold his face. Then they accompanied him to the ship.`

### ACT 21 (3 edits + 1 italic strip)
- **`21:13` (`OLV`) — Clean-Room Rewrite:** Replaced verbatim ESV (`What are you doing, weeping and breaking my heart? For I am ready not only to be bound, but even to die...`).
  - *After:* `Then Paul answered, ‘Why do you weep so and crush my heart? For I stand prepared not only to be chained, but even to die in Jerusalem for the name of the Lord Jesus.’`
- **`21:25` (`OLV`) — SR-GNT Fidelity Fix:** Replaced `we have sent a letter` (reflects Byzantine `ἐπεστείλαμεν`) with `we sent word` (matching SR-GNT `ἀπεστείλαμεν`) and freshened clause phrasing.
  - *After:* `As for the Gentiles who have believed, we sent word with our judgment that they are to keep themselves from meat offered to idols, from blood, from what is strangled, and from sexual immorality.’`
- **`21:28` (`OLV`) — SR-GNT Fidelity Fix:** Changed `against our people` to `against the people` (no `ἡμῶν` in Greek `κατὰ τοῦ λαοῦ`).
- **`21:39` (`exegetical_note`):** Stripped stray markdown italics `*civitas libera*` → `civitas libera`.

### ACT 22 (4 edits + 5 italic strips)
- **`22:14` (`OLV`) — Clean-Room Rewrite:** Reworked near-verbatim ESV (`appointed you to know his will, to see the Righteous One, and to hear a voice from his mouth`), honoring aorist `προεχειρίσατο`.
  - *After:* `Then he said, “The God of our ancestors chose you beforehand to discern his will, to behold the Righteous One, and to hear a voice spoken from his lips,`
- **`22:15` (`OLV`) — Clean-Room Rewrite:** Replaced verbatim ESV (`for you will be a witness for him to all people of what you have seen and heard`).
  - *After:* `because you will stand as his witness before all humanity to everything you have seen and heard.`
- **`22:16` (`OLV`) — Clean-Room Rewrite:** Replaced verbatim ESV (`And now why do you wait? Rise, be baptized, and wash away your sins, calling on his name.`).
  - *After:* `So why hesitate now? Stand up, receive baptism, and have your sins washed away as you invoke his name.”`
- **`22:22` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`Away with such a man from the earth! For he ought not to live!`).
  - *After:* `Up to that word they heard him out; then they lifted a roar of voices, crying, ‘Rid the earth of such a man! He has no right to remain alive!’`
- **`22:25, 22:28, 22:30` (`exegetical_note`):** Stripped 5 stray markdown italic spans (`*Lex Porcia*`, `*Lex Valeria*`, `*indicta causa*`, `*civitas*`, `*crimen*`).

### ACT 23 (1 edit + 6 italic strips)
- **`23:11` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`Take courage! For just as you have testified solemnly to the facts about me in Jerusalem...`).
  - *After:* `The next night the Lord stood at his side and said, ‘Keep up your courage! For just as you have borne solemn witness concerning me in Jerusalem, so you must bear witness in Rome as well.’`
- **`23:25, 23:26, 23:34, 23:35` (`exegetical_note`):** Stripped 6 stray markdown italic spans (`*elogium*`, `*egregius*`, `*forum originis*`, `*forum delicti*`, `*cognoscere*`, `*audiatur et altera pars*`).

### ACT 24 (1 edit + 10 italic strips)
- **`24:25` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`reasoned about righteousness, self-control, and the coming judgment, Felix became alarmed...`).
  - *After:* `Yet as Paul discoursed on righteousness, self-control, and the judgment yet to come, dread seized Felix and he replied, ‘Leave for now; when a fitting occasion opens, I will summon you.’`
- **`24:2, 24:4, 24:5, 24:14, 24:19, 24:22, 24:23, 24:26` (`exegetical_note`):** Stripped 10 stray markdown italic spans (`*captatio benevolentiae*`, `*narratio*`, `*maiestas*`, `*religio licita*`, `*cognitio*`, `*destitutio*`, `*Senatus Consultum Turpillianum*`, `*ampliatio*`, `*custodia libera*`, `*Lex Julia de repetundis*`).

### ACT 25 (2 edits)
- **`25:16` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`it is not the custom of the Romans to hand anyone over before the accused has met his accusers face to face...`).
  - *After:* `I replied that Roman practice forbids surrendering any prisoner until the accused confronts his accusers face to face and receives room to answer the indictment.`
- **`25:23` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`came with great pomp and entered the audience hall... prominent men of the city... at Festus’s command, Paul was brought in`).
  - *After:* `On the following day, therefore, Agrippa and Bernice arrived in grand pageantry and entered the audience chamber alongside the military tribunes and the eminent citizens of Caesarea; at Festus’s order, Paul was led inside.`

### ACT 26 (10 edits — 5 clean-room + 5 Codex C witness fixes)
- **`26:16` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`get up and stand on your feet; for I have appeared to you for this purpose...`).
  - *After:* `Now rise and stand upright on your feet; for this very reason I appeared to you—to designate you as a ministering attendant and a witness both of how you have seen me and of what I shall yet reveal to you,`
- **`26:16` (`exegetical_note`) — Manuscript Witness Fix:** Corrected false `C is lacunose here` to cite `C*` as extant and supporting `με` (`B, C*, 614, 1739, Peshitta`).
- **`26:17` (`OLV`) — Clean-Room & SR-GNT Fidelity Rewrite:** Removed ungrounded `your` (`ἐκ τοῦ λαοῦ`) and reworked ESV echo.
  - *After:* `rescuing you from the people and from the Gentiles, among whom I now send you`
- **`26:18` (`OLV`) — Clean-Room Rewrite:** Replaced verbatim ESV (`to open their eyes, so that they may turn from darkness to light...`).
  - *After:* `to open their eyes, turning them from darkness into light and from Satan’s authority unto God, so that they may obtain forgiveness of sins and a shared inheritance among those consecrated by faith in me.”`
- **`26:19` (`OLV`) — Clean-Room Rewrite:** Reworked classic ESV/KJV phrasing (`Therefore, King Agrippa, I was not disobedient to the heavenly vision`).
  - *After:* `And so, King Agrippa, I could not disobey that vision from heaven,`
- **`26:19` (`exegetical_note`) — Manuscript Witness Fix:** Corrected inverted Codex C statement to: `Codex Ephraemi (C) becomes lacunose here at 26:19 and remains missing through 27:16 (having been extant across 24:16–26:18).`
- **`26:22` (`exegetical_note`) — Manuscript Witness Fix:** Removed lacunose `C` from `(𝔓⁷⁴, ℵ, B, C)` → `(𝔓⁷⁴, ℵ, B; C is lacunose across 26:19–27:16)`.
- **`26:24` (`exegetical_note`) — Manuscript Witness Fix:** Removed lacunose `C` from Byzantine witness list `(C, E, 𝔐)` → `(E, 𝔐)`.
- **`26:29` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`Whether short or long, I would pray to God that not only you... might become such as I am—except for these chains.`).
  - *After:* `Paul responded, ‘In little time or in much, I pray to God that not only you, but everyone listening to me today, would come to be just as I am—apart from these chains.’`
- **`26:29` (`exegetical_note`) — Manuscript Witness Fix:** Corrected `C` lacuna start from `26:29` to `26:19` (`E from 26:29 through 28:26; C already lacunose from 26:19 through 27:16`).

### ACT 27 (3 edits)
- **`27:19` (`OLV`) — Clean-Room Rewrite:** Reworked ESV phrasing (`threw the ship’s tackle overboard with their own hands`).
  - *After:* `and on the third day with their own hands they jettisoned the ship’s rigging.`
- **`27:24` (`OLV`) — Clean-Room Rewrite:** Reworked ESV phrasing (`Do not be afraid, Paul; you must stand before Caesar...`).
  - *After:* `saying, “Fear not, Paul; before Caesar you must stand. And behold, God has graciously entrusted to you everyone sailing with you.”`
- **`27:44` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`And so it came about that everyone was brought safely to land.`).
  - *After:* `and the rest following behind, some clinging to planks and others to timbers of the vessel. Thus it came to pass that all reached the shore unharmed.`

### ACT 28 (6 edits)
- **`28:26` (`OLV`, poetry) — Clean-Room Rewrite:** Replaced verbatim ESV Isa 6:9 echo (`You will indeed hear, yet never understand; and you will indeed look, yet never perceive.`).
  - *After:* `saying:\n“Go to this people and declare:\nHearing, you will hear—yet never grasp;\nlooking, you will look—yet never see.`
- **`28:27` (`OLV`, poetry) — Clean-Room Rewrite:** Replaced near-verbatim ESV Isa 6:10 echo (`For this people’s heart has grown dull, and with their ears they can barely hear...`).
  - *After:* `For the heart of this people has grown thick,\nand their ears hear only heavily,\nand they have shut their own eyes;\nlest they should look with their eyes,\nand listen with their ears,\nand comprehend with their heart,\nand turn back—\nand I should heal them.”`
- **`28:28` (`OLV`) — Clean-Room Rewrite:** Replaced verbatim ESV (`Therefore let it be known to you that this salvation of God has been sent to the Gentiles; and they will listen!`).
  - *After:* `Know this, therefore: to the Gentiles this salvation of God has now been sent—and they will truly listen!’`
- **`28:29` (`OLV`, `byzantine_only`) — Clean-Room Rewrite:** Refreshed phrasing away from KJV/NASB (`having much dispute among themselves`).
  - *After:* `[[And after he spoke these words, the Jews went away, engaged in vigorous debate among themselves.]]`
- **`28:30` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`lived there two full years... welcomed all who came to him`).
  - *After:* `For two whole years Paul stayed in his own rented quarters, welcoming every visitor who came to see him,`
- **`28:31` (`OLV`) — Clean-Room Rewrite:** Reworked ESV echo (`proclaiming the kingdom of God and teaching about the Lord Jesus Christ with all boldness and without hindrance.`).
  - *After:* `proclaiming the kingdom of God and teaching the truths concerning the Lord Jesus Christ with complete boldness, utterly unhindered.`
