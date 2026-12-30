# Revelation 12–22 (`ODV` / `dynamic`) Prose Polish Audit Report — Batch B25

**Scope:** `json/nt/REV/ch_12.json` through `ch_22.json` (`211` verses across 11 chapters; `13` poetry verses; final NT batch!).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_12.json`–`ch_22.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `ef45fe7dfcc084a4d1df66622ba6be9ecd48ff38d0554e958b5c8d19410d09dd` |
| **After** | `ef45fe7dfcc084a4d1df66622ba6be9ecd48ff38d0554e958b5c8d19410d09dd` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta (vs. Before) | Delta (vs. OLV) | `;` Before→After | `—` Before→After | `>=32w` Sents | Poetry `\n` mm |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **REV 12** | 18 | 535 | 536 | **472** | −64 (−11.9%) | −63 | 1 → **0** | 9 → **0** | 1 → **0** | 3 → **0** |
| **REV 13** | 18 | 507 | 499 | **427** | −72 (−14.4%) | −80 | 1 → **0** | 8 → **0** | 2 → **0** | 0 → **0** |
| **REV 14** | 20 | 630 | 625 | **499** | −126 (−20.2%) | −131 | 0 → **0** | 7 → **0** | 4 → **0** | 0 → **0** |
| **REV 15** | 8 | 245 | 257 | **202** | −55 (−21.4%) | −43 | 0 → **0** | 3 → **0** | 2 → **0** | 2 → **0** |
| **REV 16** | 21 | 559 | 570 | **469** | −101 (−17.7%) | −90 | 2 → **0** | 10 → **0** | 2 → **0** | 0 → **0** |
| **REV 17** | 18 | 552 | 558 | **452** | −106 (−19.0%) | −100 | 1 → **0** | 10 → **0** | 3 → **0** | 0 → **0** |
| **REV 18** | 24 | 721 | 758 | **564** | −194 (−25.6%) | −157 | 7 → **0** | 9 → **0** | 6 → **0** | 0 → **0** |
| **REV 19** | 21 | 644 | 634 | **480** | −154 (−24.3%) | −164 | 0 → **0** | 4 → **0** | 5 → **0** | 8 → **0** |
| **REV 20** | 15 | 473 | 476 | **393** | −83 (−17.4%) | −80 | 3 → **0** | 6 → **0** | 4 → **0** | 0 → **0** |
| **REV 21** | 27 | 683 | 709 | **593** | −116 (−16.4%) | −90 | 5 → **0** | 8 → **0** | 2 → **0** | 0 → **0** |
| **REV 22** | 21 | 565 | 605 | **474** | −131 (−21.7%) | −91 | 2 → **0** | 5 → **0** | 6 → **0** | 0 → **0** |
| **TOTAL** | **211** | **6,114** | **6,227** | **5,025** | **−1,202 (−19.3%)** | **−1,089 (−17.8%)** | **22 → 0** | **79 → 0** | **37 → 0** | **13 → 0** |

- **ODV vs. OLV shift:** From **+113 words bloated** above `OLV` to **−1,089 words tighter** than `OLV`.
- **Word-to-Greek token ratio range (all 211 verses):** `0.69` (`19:18`) to `1.69` (`16:6`) — strictly inside `[0.65, 2.85]` with zero warnings.
- **Poetry line breaks (`\n`):** All `13/13` `is_poetry: true` verses (`12:10–12`, `15:3–4`, `19:1–8`) restored to exact `\n` parity with `literary`.
- **Byzantine-only flag check:** `0` verses flagged `byzantine_only` or `omitted_both` in `REV 12–22` (note: SR-GNT omits `13:7a`, faithfully excluded).

---

## 3. Notable Before / After Samples

- **Rev 12:10–12 (Heavenly hymn — poetic lineation restored, bloat trimmed, em-dashes removed):**
  - *Before (12:10):* `Then I heard a mighty voice ringing out in heaven: ‘Now the salvation, the power, and the kingdom of our God have arrived, along with the rightful authority of his Messiah! For the accuser of our brothers and sisters—the one who stood before our God accusing them day and night—has been thrown down.`
  - *After (12:10):* `Then I heard a loud voice in heaven:\n‘Now have come the salvation and power\nand kingdom of our God,\nand the authority of his Messiah!\nThe accuser of our brothers and sisters has been thrown down,\nthe one who accused them before our God day and night.`
- **Rev 13:8 (Doctrinal & SR-GNT precision preserved, em-dash removed):**
  - *Before:* `Every person anchored to this earth will worship the beast—everyone whose name has not been recorded since the creation of the world in the book of life belonging to the slaughtered Lamb.`
  - *After:* `Everyone living on the earth will worship the beast, all whose names are not written in the book of life belonging to the Lamb slaughtered from the foundation of the world.`
- **Rev 13:18 (Splitting em-dash chain, crisp modern English):**
  - *Before:* `This demands sharp wisdom: let anyone with discernment work out the number of the beast, for it stands for a human being—and its number is 666.`
  - *After:* `This calls for wisdom. Let anyone with insight calculate the number of the beast, since it is a human number. Its number is 666.`
- **Rev 15:3–4 (Song of Moses and the Lamb — poetic lineation restored, `King of the ages` locked):**
  - *Before (15:3):* `They were singing the song of Moses, the servant of God, and the song of the Lamb:\n‘How great and breathtaking are your deeds, Lord God Almighty! Completely righteous and true are all your ways, O King of the ages!`
  - *After (15:3):* `They sang the song of Moses, God’s servant, and the song of the Lamb:\n‘How great and wonderful are your works,\nLord God, the Almighty!\nJust and true are your ways,\nO King of the ages!`
- **Rev 18:11–13 (Cargo catalogue — em-dash & semicolons removed, faithful Greek nouns preserved):**
  - *Before (18:11):* `The world’s merchants also weep and grieve over her, because no one is left to buy their shiploads of merchandise anymore—`
  - *After (18:11):* `The earth’s merchants weep and mourn over her because no one buys their cargo anymore:`
- **Rev 18:8 (Quote-balance fix):**
  - Fixed a stray closing single quote (`’`) at the end of `18:8` where the heavenly voice continues uninterrupted through `18:20` (`against her.’`). Chapter 18 curly quotes are now 100% stack-balanced.
- **Rev 19:6–8 & 19:10 (Hallelujah chorus poetic lineation restored; `19:10` tightened):**
  - *Before (19:10):* `I threw myself down at his feet to worship him, but he stopped me: ‘No—do not do that! I am simply a fellow servant alongside you and your brothers and sisters who remain loyal to the testimony of Jesus. Worship God alone! For the testimony of Jesus is the animating spirit of every prophetic message.’`
  - *After (19:10):* `I fell at his feet to worship him, but he stopped me: ‘No! I am a fellow servant with you and your brothers and sisters who hold the testimony of Jesus. Worship God! The testimony of Jesus is the spirit of prophecy.’`
- **Rev 20:4–5 (Crisp multi-sentence split, `thousand years` & `first resurrection` locked):**
  - *Before (20:4):* `Then I saw thrones, and those seated on them were given the authority to judge. I also saw the souls of those who had been beheaded for their testimony to Jesus and for God’s word—those who had refused to worship the beast or its image and had never taken its mark on their foreheads or hands. They came back to life and reigned alongside Christ for a thousand years.`
  - *After (20:4):* `I saw thrones, and those seated on them were given authority to judge. I saw the souls of those beheaded for the testimony of Jesus and God’s word. They had not worshiped the beast or its image, nor taken its mark. They came to life and reigned with Christ a thousand years.`
- **Rev 22:14 (SR-GNT `πλύνοντες τὰς στολάς` preserved, tightened):**
  - *Before:* `Blessed are those who wash their robes clean, for they will have the right to eat from the tree of life and walk right through the gates into the city.`
  - *After:* `Blessed are those who wash their robes. They will have the right to the tree of life and enter the city through its gates.`

---

## 4. Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **13:8** | `the Lamb slaughtered from the foundation of the world` | `τοῦ Ἀρνίου τοῦ ἐσφαγμένου ἀπὸ καταβολῆς κόσμου` | `whose names were not written from the foundation of the world in the book of life` | Word order attaches `ἀπὸ καταβολῆς κόσμου` to `ἐσφαγμένου` (as in OAV/OLV); cf. `17:8`, where the same phrase unambiguously modifies `γέγραπται` (‘written’). Both readings are syntactically defensible. |
| **13:18** | `666` (`six hundred sixty-six`) | `ἑξακόσιοι ἑξήκοντα ἕξ` (χξϛ) | `616` (`χιϛ`, 𝔓115, Codex Ephraemi [C]) | Minor yet famous textual variant reflecting the Greek vs. Latin spelling of *Nero Caesar* in Hebrew gematria (`נרון קסר` = 666; `נרו קסר` = 616). SR-GNT and BYZ both read `666`. |
| **14:11** | `the smoke of their torment rises forever and ever` | `ὁ καπνὸς τοῦ βασανισμοῦ αὐτῶν εἰς αἰῶνας αἰώνων ἀναβαίνει` | `into the ages of ages` (literal Semitic idiom) | Anarthrous `εἰς αἰῶνας αἰώνων` echoes Isa 34:10 LXX. Preserves eternal duration faithfully per glossary lock (`forever and ever`); cf. `19:3`, `20:10`. |
| **15:6** | `pure, gleaming stone` | `λίθον καθαρὸν λαμπρόν` (SR-GNT) | `pure, bright linen` (`λίνον`, BYZ) | Single-letter textual crux: SR-GNT follows A, C, 2053, and Vulgate (`λίθον`, recalling Ezek 28:13’s bejeweled sanctuary figure); BYZ reads `λίνον` (`linen`, harmonized with priestly attire and `19:8, 14`). |
| **17:12** | `ten kings who have received a kingdom in this way` | `δέκα βασιλεῖς εἰσιν, οἵτινες βασιλείαν οὕτω ἔλαβον` (SR-GNT) | `who have not yet received a kingdom` (`οὔπω`, BYZ) | Single-letter divergence: SR-GNT reads `οὕτω` (`in this manner`, supported by Codex Alexandrinus [A]); BYZ reads `οὔπω` (`not yet`), framing the ten rulers as future client kings. |
| **19:10** | `the testimony of Jesus is the spirit of prophecy` | `ἡ γὰρ μαρτυρία Ἰησοῦ ἐστιν τὸ πνεῦμα τῆς προφητείας` | `the testimony about Jesus` (objective) vs. `the testimony given by Jesus` (subjective) | Classic Johannine genitive ambiguity: subjective genitive aligns with `1:2, 9` and `22:20` (Christ’s own faithful witness inspiring prophecy); objective genitive stresses prophetic proclamation centered on Jesus. |
| **20:4–5** | `They came to life and reigned with Christ a thousand years. The rest of the dead did not come to life until the thousand years ended.` | `καὶ ἔζησαν καὶ ἐβασίλευσαν ... Οἱ λοιποὶ τῶν νεκρῶν οὐκ ἔζησαν, ἄχρι τελεσθῇ τὰ χίλια ἔτη` | `reigned with Christ` (`living spiritually` vs. `bodily resurrection`); `until` (`not during` vs. `immediately after`) | Eschatological crux spanning premillennial, amillennial, and postmillennial readings. Keeping plain `came to life`, `thousand years`, `until`, and `first resurrection` leaves interpretive frameworks open to the reader. |
| **21:27** | `nor anyone practicing abomination or falsehood` | `καὶ ὁ ποιῶν βδέλυγμα καὶ ψεῦδος` (SR-GNT) | `nor anything that practices abomination or falsehood` (`καὶ ποιοῦν`, BYZ) | SR-GNT personalizes the participle (`ὁ ποιῶν`, masculine singular, ‘anyone who practices’); BYZ keeps neuter `ποιοῦν` matching `πᾶν κοινόν` (‘anything unclean’). |
| **22:14** | `Blessed are those who wash their robes` | `μακάριοι οἱ πλύνοντες τὰς στολὰς αὐτῶν` (SR-GNT) | `Blessed are those who do his commandments` (`οἱ ποιοῦντες τὰς ἐντολὰς αὐτοῦ`, BYZ) | Famous final beatitude crux: SR-GNT follows ℵ, A, 1006, 1841, and Vulgate, directly echoing `7:14` (robes washed white in the Lamb’s blood); BYZ reflects an ethical transcription shift (`ποιοῦντες` / `ἐντολάς`). |

---

## 5. Verifier & Gate Results

Executed `export_nt.audit_chapter("REV", ch, src, tr)` plus full structural, quote-stack, Bible-ese, whitespace, and NFC checks across all 11 chapters:

```text
ch_12: v=18 OLV=535 ODV=472 d= -63 ;= 0 em= 0 >=32w= 0 poet= 3(mm=0) ascii=0 br=0 it=0 nfc=0 errs=0 warns=0
ch_13: v=18 OLV=507 ODV=427 d= -80 ;= 0 em= 0 >=32w= 0 poet= 0(mm=0) ascii=0 br=0 it=0 nfc=0 errs=0 warns=0
ch_14: v=20 OLV=630 ODV=499 d=-131 ;= 0 em= 0 >=32w= 0 poet= 0(mm=0) ascii=0 br=0 it=0 nfc=0 errs=0 warns=0
ch_15: v= 8 OLV=245 ODV=202 d= -43 ;= 0 em= 0 >=32w= 0 poet= 2(mm=0) ascii=0 br=0 it=0 nfc=0 errs=0 warns=0
ch_16: v=21 OLV=559 ODV=469 d= -90 ;= 0 em= 0 >=32w= 0 poet= 0(mm=0) ascii=0 br=0 it=0 nfc=0 errs=0 warns=0
ch_17: v=18 OLV=552 ODV=452 d=-100 ;= 0 em= 0 >=32w= 0 poet= 0(mm=0) ascii=0 br=0 it=0 nfc=0 errs=0 warns=0
ch_18: v=24 OLV=721 ODV=564 d=-157 ;= 0 em= 0 >=32w= 0 poet= 0(mm=0) ascii=0 br=0 it=0 nfc=0 errs=0 warns=0
ch_19: v=21 OLV=644 ODV=480 d=-164 ;= 0 em= 0 >=32w= 0 poet= 8(mm=0) ascii=0 br=0 it=0 nfc=0 errs=0 warns=0
ch_20: v=15 OLV=473 ODV=393 d= -80 ;= 0 em= 0 >=32w= 0 poet= 0(mm=0) ascii=0 br=0 it=0 nfc=0 errs=0 warns=0
ch_21: v=27 OLV=683 ODV=593 d= -90 ;= 0 em= 0 >=32w= 0 poet= 0(mm=0) ascii=0 br=0 it=0 nfc=0 errs=0 warns=0
ch_22: v=21 OLV=565 ODV=474 d= -91 ;= 0 em= 0 >=32w= 0 poet= 0(mm=0) ascii=0 br=0 it=0 nfc=0 errs=0 warns=0
TOTAL: v=211 OLV=6114 ODV=5025 d=-1089 ;=0 em=0 >=32w=0 poet=13 errs=0 warns=0
RATIO RANGE: 0.69 (19:18) to 1.69 (16:6)
SHA256 BEFORE: ef45fe7dfcc084a4d1df66622ba6be9ecd48ff38d0554e958b5c8d19410d09dd
SHA256 AFTER : ef45fe7dfcc084a4d1df66622ba6be9ecd48ff38d0554e958b5c8d19410d09dd
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 11 chapters (`ch_12`–`ch_22`).
- **True `>=32w` sentences:** `0` across all 211 verses (note: `14:13` contains two distinct quoted sentences of 18 and 17 words split across `.”’ ‘Yes,`).
- **Poetry line counts (`\n`):** `13/13` `is_poetry: true` verses match `literary` line count exactly (`12:10–12`, `15:3–4`, `19:1–8`).
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% stack-balanced across all 11 chapters (including fixing stray `’` at `18:8`); `0` straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** `0` single brackets `[...]`, `0` markdown italics (`*`, `_`), `0` whitespace/double-space/CR issues, `100%` Unicode NFC clean.
- **Bible-ese check:** `0` hits (`For ` sentence openers, `Therefore`, `Behold`, `Indeed`, `assemble`, `multitude`, `lest`, `thereof`, `unto`, `millennium`, `millennial`).
- **Doctrinal & `REV_glossary.json` locks:** Verified intact (`Lamb`, `throne`, `living creature`, `dragon`, `beast`, `bowl`, `temple`, `altar`, `blood`, `slaughter`, `worship`, `glory`, `honor`, `power`, `kingdom`, `patient endurance`, `God’s holy people`, `servant`/`slave`, `wrath`/`fury`, `sharp sword`, `mark`, `book of life`/`scroll`, `forever and ever`, `King of the ages`, `thousand years`, `first resurrection`, `second death`, `lake of fire`, `from the foundation of the world` at `13:8`, `666` at `13:18`, `stone` at `15:6`, `in this way` at `17:12`, `dipped in blood` at `19:13`, `wash their robes` at `22:14`).
- **Register:** Elevated, dignified, uncontracted cadence preserved across all apocalyptic visions, heavenly hymns (`12:10–12`, `15:3–4`, `16:5–7`, `19:1–8`), New Jerusalem visions, and closing blessings/warnings (`22:18–21`).
