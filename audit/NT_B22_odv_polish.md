# Batch B22: James, 1 Peter, and 2 Peter (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/{JAS,1PE,2PE}\ch_*.json` (`274` verses across 13 chapters: `JAS` 1–5 [108v], `1PE` 1–5 [105v], `2PE` 1–3 [61v]; `0` poetry verses; `0` `byzantine_only`/`omitted_both` verses).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (all 13 chapter files, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `ca2bb3e4f9ba6d1fd314e2c65c77c16f0ecbca5d3e2e27da1296d840cf85cf55` |
| **After** | `ca2bb3e4f9ba6d1fd314e2c65c77c16f0ecbca5d3e2e27da1296d840cf85cf55` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta vs. Before | `;` Before→After | `—` Before→After | `>=32w` Sents | Ratio Range |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **JAS 1** | 27 | 555 | 655 | **504** | −151 (−23.1%) | 2 → **0** | 8 → **0** | 5 → **0** | 0.93–1.86 |
| **JAS 2** | 26 | 558 | 635 | **507** | −128 (−20.2%) | 0 → **0** | 5 → **0** | 2 → **0** | 0.86–1.91 |
| **JAS 3** | 18 | 388 | 440 | **360** | −80 (−18.2%) | 3 → **0** | 5 → **0** | 1 → **0** | 0.81–1.73 |
| **JAS 4** | 17 | 389 | 458 | **345** | −113 (−24.7%) | 1 → **0** | 4 → **0** | 0 → **0** | 0.88–1.69 |
| **JAS 5** | 20 | 495 | 539 | **414** | −125 (−23.2%) | 0 → **0** | 6 → **0** | 1 → **0** | 0.93–1.69 |
| **JAS Sub** | **108** | **2,385** | **2,727** | **2,130** | **−597 (−21.9%)** | **6 → 0** | **28 → 0** | **9 → 0** | **0.81–1.91** |
| **1PE 1** | 25 | 605 | 690 | **558** | −132 (−19.1%) | 2 → **0** | 12 → **0** | 4 → **0** | 1.07–1.89 |
| **1PE 2** | 25 | 563 | 610 | **496** | −114 (−18.7%) | 6 → **0** | 6 → **0** | 3 → **0** | 0.71–1.93 |
| **1PE 3** | 22 | 542 | 611 | **475** | −136 (−22.3%) | 2 → **0** | 8 → **0** | 4 → **0** | 0.90–1.89 |
| **1PE 4** | 19 | 443 | 490 | **380** | −110 (−22.4%) | 1 → **0** | 5 → **0** | 4 → **0** | 1.00–2.00 |
| **1PE 5** | 14 | 284 | 337 | **270** | −67 (−19.9%) | 2 → **0** | 4 → **0** | 2 → **0** | 0.92–1.68 |
| **1PE Sub** | **105** | **2,437** | **2,738** | **2,179** | **−559 (−20.4%)** | **13 → 0** | **35 → 0** | **17 → 0** | **0.71–2.00** |
| **2PE 1** | 21 | 514 | 577 | **447** | −130 (−22.5%) | 1 → **0** | 1 → **0** | 6 → **0** | 0.78–1.50 |
| **2PE 2** | 22 | 577 | 639 | **488** | −151 (−23.6%) | 3 → **0** | 10 → **0** | 4 → **0** | 1.07–1.80 |
| **2PE 3** | 18 | 490 | 548 | **420** | −128 (−23.4%) | 0 → **0** | 8 → **0** | 4 → **0** | 1.00–1.67 |
| **2PE Sub** | **61** | **1,581** | **1,764** | **1,355** | **−409 (−23.2%)** | **4 → 0** | **19 → 0** | **14 → 0** | **0.78–1.80** |
| **TOTAL** | **274** | **6,403** | **7,229** | **5,664** | **−1,565 (−21.6%)** | **23 → 0** | **82 → 0** | **40 → 0** | **0.71–2.00** |

- **ODV vs. OLV shift:** From **+826 words bloated** above OLV to **−739 words tighter** than OLV (every single one of the 13 chapters is now tighter than OLV).
- **Word-to-Greek ratio range (all 274 verses):** `0.71` (`1PE 2:1`) to `2.00` (`1PE 4:5`) — well inside `[0.65, 2.85]` (previously peaked at `2.64` in `2PE 2:6`).

---

## 3. Notable Before / After Samples

- **JAS 1:5 (Removing em-dashes, trimming padding, crisp conversational exhortation):**
  - *Before:* If any of you realizes you are short on wisdom, ask God for it—he gives to everyone with an open hand and never scolds you for asking—and he will gladly give it to you.
  - *After:* If any of you lacks wisdom, ask God. He gives generously to everyone without scolding you, and he’ll give it to you.
- **JAS 2:14 & 2:24 (Faith and works — doctrinal precision preserved):**
  - *Before (2:14):* My brothers and sisters, what good does it do if someone claims to have faith when their actions show none of it? Can that kind of faith save them?
  - *After (2:14):* My brothers and sisters, what good is it if someone claims to have faith but has no actions to show for it? Can that faith save them?
  - *Before (2:24):* So you can see that a person is shown to be right with God by what they do, and not by faith alone.
  - *After (2:24):* You can see that a person is shown to be right with God by what they do, not by faith alone.
- **JAS 5:4 (Splitting 38-word sentence and cutting em-dash parenthetical):**
  - *Before:* Listen! The unpaid wages of the farmhands who harvested your fields—wages you held back from them—are crying out against you, and the desperate cries of those harvesters have reached the ears of the Lord of Heaven’s Armies.
  - *After:* Listen! The wages you held back from the workers who harvested your fields are crying out. The harvesters’ cries have reached the ears of the Lord of Heaven’s Armies.
- **1PE 1:1–2 (Election/foreknowledge preserved, tightened cleanly):**
  - *Before (1:2):* chosen in keeping with the foreknowing purpose of God the Father, set apart by the Spirit’s sanctifying work to obey Jesus Christ and be cleansed by the sprinkling of his blood. May grace and peace abound to you in ever greater measure.
  - *After (1:2):* You were chosen according to the foreknowledge of God the Father, set apart by the Spirit’s sanctifying work, for obedience to Jesus Christ and the sprinkling of his blood. May grace and peace multiply to you.
- **1PE 1:12 (Splitting 50-word multi-clause sentence):**
  - *Before:* God revealed to them that their ministry was not for their own generation, but for yours, concerning the very truths now declared to you by the messengers who brought you the good news through the Holy Spirit sent from heaven—wonders that even angels lean in eagerly to gaze upon.
  - *After:* God revealed to them that they weren’t serving themselves, but you. They spoke of the truths now announced to you through those who preached the good news by the Holy Spirit sent from heaven. Even angels long to look into these things.
- **1PE 3:18–21 (Splitting long sentences, preserving Greek ambiguity & doctrinal accuracy):**
  - *After (3:18):* Christ also died once for all for sins, the righteous for the unrighteous, to bring you to God. He was put to death in the flesh, yet made alive in the Spirit,
  - *After (3:19):* in which he also went and made a proclamation to the spirits in prison.
  - *After (3:21):* Baptism, which corresponds to this, now saves you. It is not washing dirt from the body, but a pledge to God from a clear conscience, through the resurrection of Jesus Christ.
- **1PE 4:11 & 5:10–11 (Doxologies kept dignified and uncontracted):**
  - *After (4:11):* If anyone speaks, let them speak the very words of God. If anyone serves, let them serve with the strength God supplies. Then in everything God will be honored through Jesus Christ. To him be the glory and power forever and ever. Amen.
  - *After (5:10–11):* And after you have suffered a little while, the God of all grace, who called you into his eternal glory in Christ, will himself restore, confirm, and strengthen you. / To him be the power forever and ever. Amen.
- **1PE 5:13 (Removing interpretive gloss `church`):**
  - *Before:* Your sister church in Babylon, chosen right alongside you, sends you her greetings, and so does my spiritual son Mark.
  - *After:* She who is in Babylon, chosen alongside you, sends greetings, and so does my son Mark.
- **2PE 1:1 (Granville Sharp Christology preserved):**
  - *Before:* From Simon Peter, a servant and apostle of Jesus Christ, to everyone who shares the very same priceless faith we were given through the righteousness of our God and Savior, Jesus Christ:
  - *After:* From Simon Peter, a servant and apostle of Jesus Christ, to those who share a faith as precious as ours through the righteousness of our God and Savior, Jesus Christ.
- **2PE 1:6–7 (Symmetric parallel cadence, lifting `2PE 1:6` ratio from 0.67 to 0.78):**
  - *After (1:6):* and to knowledge add self-control, to self-control add perseverance, and to perseverance add godliness,
  - *After (1:7):* and to godliness add family affection, and to family affection add love.
- **2PE 2:1 & 2:4 (Key doctrinal locks preserved: `Master who bought them`, `Tartarus`):**
  - *After (2:1):* False prophets also arose among the people, just as false teachers will appear among you. They’ll secretly bring in destructive heresies, even denying the Master who bought them, bringing swift destruction on themselves.
  - *After (2:4):* God didn’t spare even angels when they sinned. He cast them into Tartarus in pits of gloom, holding them for judgment.
- **2PE 3:9–10 (Crisp sentences, SR-GNT `εὑρεθήσεται` preserved):**
  - *After (3:9):* The Lord isn’t slow about his promise, as some think slowness is. He’s patient with you, not wanting anyone to perish, but everyone to come to repentance.
  - *After (3:10):* Still, the day of the Lord will come like a thief. The heavens will vanish with a roar, the elements will dissolve in intense heat, and the earth and all deeds in it will be laid bare.

---

## 4. Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **JAS 2:14** | `Can that faith save them?` | `Μὴ δύναται ἡ πίστις σῶσαι αὐτόν;` | `Can faith save that person?` / `Can such faith save them?` | Anaphoric article `ἡ` points back to the bare, workless claim to faith just described; `Μὴ` expects the answer ‘no.’ |
| **JAS 4:5** | `‘The Spirit God placed in us longs with jealous devotion’?` | `Πρὸς φθόνον ἐπιποθεῖ τὸ Πνεῦμα ὃ κατῴκισεν ἐν ἡμῖν;` | `‘The spirit he caused to dwell in us yearns with envy’?` | Famous NT crux: either the divine Holy Spirit yearning jealously for believers’ loyalty, or the human spirit/disposition inclined toward envy (cf. `κατῴκισεν` SR-GNT active vs. Byzantine passive). |
| **1PE 3:19** | `in which he also went and made a proclamation to the spirits in prison.` | `ἐν ᾧ καὶ τοῖς ἐν φυλακῇ πνεύμασιν πορευθεὶς ἐκήρυξεν,` | `In that Spirit, he went and preached to the spirits in prison` | `ἐν ᾧ` leaves open whether Christ proclaimed victory in the Spirit (`Πνεύματι`, v. 18), or ‘in which state/occasion.’ `πνεύμασιν` may denote rebellious angelic beings (Gen 6 / 1 En.) or disembodied human spirits; `ἐκήρυξεν` is neutral (‘proclaimed,’ not necessarily gospel offer). |
| **1PE 3:21** | `a pledge to God from a clear conscience` | `συνειδήσεως ἀγαθῆς ἐπερώτημα εἰς Θεόν` | `an appeal to God for a clear conscience` | Rare legal/papyrus noun `ἐπερώτημα` can mean either a formal ‘pledge/stipulation’ given *from* a good conscience (subjective genitive) or an ‘appeal/request’ *for* a good conscience (objective genitive). |
| **1PE 4:6** | `even to those who’ve died` | `καὶ νεκροῖς εὐηγγελίσθη` | `even to the dead` (in the realm of the dead) | Debated whether `νεκροῖς` means believers who heard the gospel during life and have since died, or souls who heard Christ after death (linked to 3:19). Keeping it unadorned avoids forcing either view. |
| **2PE 1:1** | `our God and Savior, Jesus Christ` | `τοῦ Θεοῦ ἡμῶν καὶ Σωτῆρος Ἰησοῦ Χριστοῦ` | `our God and our Savior, Jesus Christ` | Standard Granville Sharp construction (article + noun + `καί` + noun, singular personal) strongly favors reading both titles as referring to Jesus Christ; the alternative separates the Father (`God`) and `Jesus Christ` (`Savior`). |
| **2PE 1:4** | `share in the divine nature` | `γένησθε θείας κοινωνοὶ φύσεως` | `become partakers of divine nature` / `share in God’s moral character` | Hellenistic philosophical/ethical idiom (`θεία φύσις`) denoting participatory union in God’s incorruptible life and moral likeness—never ontological absorption into deity. |
| **2PE 2:1** | `the Master who bought them` | `τὸν ἀγοράσαντα αὐτοὺς Δεσπότην` | `the Sovereign Lord who redeemed them` | `δεσπότης` emphasizes absolute ownership/sovereignty (echoing household-master imagery). Interpreters debate whether `bought them` marks genuine redemption (warning against apostasy) or the false teachers’ professed/covenantal claim. |
| **2PE 3:9** | `patient with you, not wanting anyone to perish, but everyone to come to repentance.` | `μακροθυμεῖ εἰς ὑμᾶς, μὴ βουλόμενός τινας ἀπολέσθαι, ἀλλὰ πάντας εἰς μετάνοιαν χωρῆσαι.` | `patient for your sake, not wishing any [of you] to perish...` | `εἰς ὑμᾶς` addresses believers, prompting debate whether `τινας / πάντας` scopes over the elect community or humanity universally. `χωρῆσαι` literally means ‘make room / advance into.’ |
| **2PE 3:10** | `the earth and all deeds in it will be laid bare.` | `καὶ γῆ καὶ τὰ ἐν αὐτῇ ἔργα εὑρεθήσεται.` | `will be found [by God for judgment]` (cf. Byz. `burned up`) | SR-GNT adopts the harder early reading `εὑρεθήσεται` (‘will be found / laid bare / exposed’) rather than Byzantine `κατακαήσεται` (‘will be burned up’) or conjecture `οὐχ εὑρεθήσεται` (‘will not be found’). |

---

## 5. Verifier & Gate Results

Executed `export_nt.audit_chapter(book, ch, src, tr)` plus structural, typographical, and SHA-256 checks across all 13 chapters:

```text
Ch        Vs   OLV   ODV  Diff   ;   — >=32  MinR  MaxR  E  W Poet Byz
JAS 01   27   555   504   -51   0   0    0  0.93  1.86  0  0    0   0
JAS 02   26   558   507   -51   0   0    0  0.86  1.91  0  0    0   0
JAS 03   18   388   360   -28   0   0    0  0.81  1.73  0  0    0   0
JAS 04   17   389   345   -44   0   0    0  0.88  1.69  0  0    0   0
JAS 05   20   495   414   -81   0   0    0  0.93  1.69  0  0    0   0
1PE 01   25   605   558   -47   0   0    0  1.07  1.89  0  0    0   0
1PE 02   25   563   496   -67   0   0    0  0.71  1.93  0  0    0   0
1PE 03   22   542   475   -67   0   0    0  0.90  1.89  0  0    0   0
1PE 04   19   443   380   -63   0   0    0  1.00  2.00  0  0    0   0
1PE 05   14   284   270   -14   0   0    0  0.92  1.68  0  0    0   0
2PE 01   21   514   447   -67   0   0    0  0.78  1.50  0  0    0   0
2PE 02   22   577   488   -89   0   0    0  1.07  1.80  0  0    0   0
2PE 03   18   490   420   -70   0   0    0  1.00  1.67  0  0    0   0
------------------------------------------------------------------------------
TOTAL    274  6403  5664  -739   0   0    0  0.71  2.00  0  0    0   0
Min ratio: 0.71 (1PE 2:1) | Max ratio: 2.00 (1PE 4:5)
Poetry bad: 0 | Byz bad: 0 | ASCII quotes: 0 | DQ bad: 0 | Single brackets: 0 | MD italics: 0 | NFC bad: 0
BASELINE SHA256: ca2bb3e4f9ba6d1fd314e2c65c77c16f0ecbca5d3e2e27da1296d840cf85cf55
CURRENT  SHA256: ca2bb3e4f9ba6d1fd314e2c65c77c16f0ecbca5d3e2e27da1296d840cf85cf55
SHA-256 VERIFICATION: 100% IDENTICAL!
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 13 chapters.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter; zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), zero semicolons (`;`), zero em-dashes (`—`), zero sentences `>= 32` words, 100% Unicode NFC clean.
- **Poetry & text-critical parity:** `0` `is_poetry: true` verses and `0` `byzantine_only`/`omitted_both` verses in Batch B22 (all verified).
- **Glossary locks (`GENERAL_glossary.json`):** `brothers and sisters` (mixed vocative `ἀδελφοί`, vs. singular `brother` for Silvanus/Paul), `law` (10× in JAS), `poor` (4× in JAS 2), `faith`/`actions`/`shown to be right with God` (JAS 2:14–26), `chosen`/`temporary residents`/`foreknowledge` (1PE 1:1–2), `commendable`/`favor` (1PE 2:19–20), lowercase `master` (1PE 3:6), `make ... well` (JAS 5:15), `our God and Savior, Jesus Christ` (2PE 1:1), `false teachers` / `destructive heresies` / `Master who bought them` (2PE 2:1), `Tartarus` (2PE 2:4), `angelic majesties` (2PE 2:10), `slaves` (2PE 2:19), `true knowledge` / `godliness` / `coming` — all verified intact.
- **Contractions & tone:** Natural curly-apostrophe (`’`) contractions applied in conversational exhortation (especially James and pastoral prose), with all OT quotations, the Transfiguration voice (`2PE 1:17`), proverbs (`2PE 2:22`), and doxologies (`1PE 4:11`, `1PE 5:10–11`, `2PE 3:18`) kept dignified and uncontracted.
