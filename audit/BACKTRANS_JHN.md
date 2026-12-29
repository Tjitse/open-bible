# Pass C — Two-Stage Blind Back-Translation Audit: Gospel of John (`JHN` 1, 3, 6, 8, 10, 14, 17)

**Method:** Strict two-stage clean-room audit.
- **Stage 1 (Blind):** Read only `verse`, `literary` (`OLV`), and `dynamic` (`ODV`) across all 316 verses of `JHN` 1 (51), 3 (36), 6 (71), 8 (59), 10 (42), 14 (31), and 17 (26) with zero visibility into `data/nt/`, `analytical` (`OAV`), `glossary.json`, or `exegetical_note`.
- **Stage 2 (Greek Verification & Surgical Fix):** Checked every Stage-1 flag against raw SR-GNT Greek tokens, morphological parses, Byzantine diffs, `CHARTER.md`, and `data/nt/JHN/glossary.json`. Applied **24 surgical edits across 19 verses**; preserved all locked Johannine glossary terms (`λόγος`, `μονογενής`, `σκηνόω`, `χάρις καὶ ἀλήθεια`, `πιστεύω`, `σημεῖον`, `ἐγώ εἰμι`, `παράκλητος`, `Ἰουδαῖος`) and Rule 1 past-tense narrative historical presents in `OLV`.
- **Automated Gate (`export_nt.audit_chapter`):** **0 errors, 0 warnings** across all 7 chapters (`JHN 01, 03, 06, 08, 10, 14, 17`).

---

## Summary Table

| Chapter | Verses | Stage-1 Flags | Fixes Applied | Audit Result |
|---|---:|---:|---:|---|
| `JHN 1` | 51 | 16 | 3 (`1:40`, `1:43`, `1:48`) | 0 errors, 0 warnings |
| `JHN 3` | 36 | 12 | 3 (`3:2`, `3:11`, `3:34`) | 0 errors, 0 warnings |
| `JHN 6` | 71 | 28 | 6 (`6:7`, `6:13`, `6:31`, `6:41`, `6:52`, `6:63`) | 0 errors, 0 warnings |
| `JHN 8` | 59 | 14 | 5 (`8:15`, `8:51` ×2, `8:52` ×2) | 0 errors, 0 warnings |
| `JHN 10` | 42 | 11 | 3 (`10:11`, `10:28`, `10:30`) | 0 errors, 0 warnings |
| `JHN 14` | 31 | 11 | 2 (`14:7` ×2) | 0 errors, 0 warnings |
| `JHN 17` | 26 | 17 | 2 (`17:8` ×2) | 0 errors, 0 warnings |
| **Total** | **316** | **109** | **24 edits (19 verses)** | **0 errors, 0 warnings** |

---

## Part 1: Applied Surgical Fixes (Before / After Diffs)

### `JHN 1`
1. **`1:40` (`OLV`) — Ambiguous pronoun (`αὐτῷ`)**
   - Stage-1 flag: `followed him` grammatically points back to `John` rather than `Jesus`.
   - Greek: `τῶν ἀκουσάντων παρὰ Ἰωάννου, καὶ ἀκολουθησάντων αὐτῷ.` (Refers to Jesus, cf. 1:37.)
   - **Before:** `...who had heard this from John and followed him;`
   - **After:**  `...who had heard this from John and followed Jesus;`
2. **`1:43` (`OLV`) — Ambiguous double pronoun (`he`) before delayed subject**
   - Stage-1 flag: Following 1:42 (Simon/Peter + Jesus), `he resolved... he found` leaves the subject unclear until the third clause.
   - Greek: `Τῇ ἐπαύριον ἠθέλησεν ἐξελθεῖν εἰς τὴν Γαλιλαίαν. Καὶ εὑρίσκει Φίλιππον, καὶ λέγει αὐτῷ ὁ Ἰησοῦς...`
   - **Before:** `On the following day he resolved to set out for Galilee, and he found Philip; and Jesus said to him, ‘Follow me.’`
   - **After:**  `On the following day Jesus resolved to set out for Galilee, and he found Philip and said to him, ‘Follow me.’`
3. **`1:48` (`ODV`) — Spurious inserted adverb**
   - Stage-1 flag: `How do you truly know me?` sounds unnatural and inserts an ungrounded intensifier.
   - Greek: `“Πόθεν με γινώσκεις;”` (No adverb corresponding to `truly`.)
   - **Before:** `‘How do you truly know me?’`
   - **After:**  `‘How do you know me?’`

### `JHN 3`
4. **`3:2` (`OLV`) — Dangling pronoun across chapter boundary**
   - Stage-1 flag: `This man came to him` has no antecedent in 3:1 (which ends with `Judean authorities`).
   - Greek: `οὗτος ἦλθεν πρὸς αὐτὸν νυκτὸς`
   - **Before:** `This man came to him by night`
   - **After:**  `This man came to Jesus by night`
5. **`3:11` (`OLV`) — Lost singular-to-plural addressee shift**
   - Stage-1 flag: `OLV` marks plural `you all` in 1:51 and 3:7, but leaves `you` unmarked here immediately after singular `σοι` (`I say to you`).
   - Greek: `λέγω σοι ... τὴν μαρτυρίαν ἡμῶν οὐ λαμβάνετε.` (`2S` → `2P`)
   - **Before:** `yet you do not receive our testimony.`
   - **After:**  `yet you all do not receive our testimony.`
6. **`3:34` (`OLV`) — Ambiguous subject (`he`)**
   - Stage-1 flag: `since not by measure does he give the Spirit` could be misread as the Son (`he whom God sent`) rather than God the Father.
   - Greek: `Ὃν γὰρ ἀπέστειλεν ὁ Θεὸς, τὰ ῥήματα τοῦ Θεοῦ λαλεῖ, οὐ γὰρ ἐκ μέτρου δίδωσιν τὸ Πνεῦμα.` (`BYZ` explicitly supplies `ὁ θεός`.)
   - **Before:** `since not by measure does he give the Spirit.`
   - **After:**  `since God does not give the Spirit by measure.`

### `JHN 6`
7. **`6:7` (`OLV`) — Awkward phrasing**
   - Stage-1 flag: `Two hundred denarii of loaves` is unidiomatic English.
   - Greek: `Διακοσίων δηναρίων ἄρτοι` (genitive of price/value).
   - **Before:** `Two hundred denarii of loaves`
   - **After:**  `Two hundred denarii worth of loaves`
8. **`6:13` (`ODV`) — Omitted participial phrase (`τοῖς βεβρωκόσιν`)**
   - Stage-1 flag: `ODV` dropped `after everyone had eaten` (present in `OLV`).
   - Greek: `ἃ ἐπερίσσευσαν τοῖς βεβρωκόσιν.` (Note: `βεβρωκόσιν` is a NT hapax legomenon!)
   - **Before:** `with leftover pieces from those five barley loaves.`
   - **After:**  `with leftover pieces from those five barley loaves after everyone had eaten.`
9. **`6:31` (`OLV`) — Ungrammatical conflation + lexical drift (`desert` vs. `wilderness`)**
   - Stage-1 flag: `just as Scripture stands written` is ungrammatical English.
   - Greek: `ἐν τῇ ἐρήμῳ, καθώς ἐστιν γεγραμμένον` (impersonal periphrastic perfect passive).
   - **Before:** `Our forefathers ate manna in the desert; just as Scripture stands written,`
   - **After:**  `Our forefathers ate manna in the wilderness; just as it stands written,`
10. **`6:41` (`OLV`) — Glossary drift (`Ἰουδαῖοι`)**
    - Stage-1 flag: `the Jewish leaders` breaks consistency with `the Judean authorities` used in 31 of 33 official-leadership occurrences across `JHN`.
    - Greek: `οἱ Ἰουδαῖοι` (`glossary.json` #21: `literary: "Judean authorities"`).
    - **Before:** `At this, the Jewish leaders were grumbling`
    - **After:**  `At this, the Judean authorities were grumbling`
11. **`6:52` (`OLV`) — Glossary drift (`Ἰουδαῖοι`)**
    - Stage-1 flag: Same drift as `6:41` (2 of 33 occurrences across `JHN`).
    - Greek: `οἱ Ἰουδαῖοι` (`glossary.json` #21).
    - **Before:** `At this, the Jewish leaders were arguing fiercely`
    - **After:**  `At this, the Judean authorities were arguing fiercely`
12. **`6:63` (`ODV`) — Theological weakening / loose paraphrase**
    - Stage-1 flag: `are full of spirit` weakens the Johannine predicate (`are spirit`) into sounding merely enthusiastic/spirited.
    - Greek: `πνεῦμά ἐστιν καὶ ζωή ἐστιν.`
    - **Before:** `The words I have spoken to you are full of spirit and true life.`
    - **After:**  `The words I have spoken to you are spirit, and they are true life.`

### `JHN 8`
13. **`8:15` (`ODV`) — Subtle theological shift**
    - Stage-1 flag: `I am not here to judge anyone` inserts a purpose claim not in Greek, slightly blurring against 8:16 and 9:39.
    - Greek: `ἐγὼ οὐ κρίνω οὐδένα.` (simple present indicative).
    - **Before:** `whereas I am not here to judge anyone.`
    - **After:**  `whereas I judge no one.`
14. **`8:51` (`OLV` & `ODV`) — Awkward calque (`never ... forever`)**
    - Stage-1 flag: `never behold death forever` / `never see death forever` reads as tautological English.
    - Greek: `θάνατον οὐ μὴ θεωρήσῃ εἰς τὸν αἰῶνα.`
    - **OLV Before:** `he shall never behold death forever.’`
    - **OLV After:**  `he shall never behold death—not for all eternity.’`
    - **ODV Before:** `will never see death forever.’`
    - **ODV After:**  `will never see death—not for all eternity.’`
15. **`8:52` (`OLV` & `ODV`) — Awkward calque (`never ... forever`)**
    - Stage-1 flag: Matches `8:51`.
    - Greek: `οὐ μὴ γεύσηται θανάτου εἰς τὸν αἰῶνα.`
    - **OLV Before:** `he shall never taste death forever.”`
    - **OLV After:**  `he shall never taste death—not for all eternity.”`
    - **ODV Before:** `will never taste death forever.”`
    - **ODV After:**  `will never taste death—not for all eternity.”`

### `JHN 10`
16. **`10:11` (`ODV`) — Broken anadiplosis (`good` → `A truly noble`)**
    - Stage-1 flag: Second sentence shifts definite title `the good shepherd` to indefinite `A truly noble shepherd`.
    - Greek: `Ἐγώ εἰμι ὁ ποιμὴν ὁ καλός. Ὁ ποιμὴν ὁ καλὸς τὴν ψυχὴν αὐτοῦ τίθησιν...` (exact repetition).
    - **Before:** `A truly noble shepherd lays down his own life`
    - **After:**  `The good shepherd lays down his own life`
17. **`10:28` (`OLV`) — Awkward calque (`by no means ... forever`)**
    - Stage-1 flag: Matches `8:51–52` (`ODV` already smoothed this nicely).
    - Greek: `οὐ μὴ ἀπόλωνται, εἰς τὸν αἰῶνα`
    - **Before:** `they shall by no means perish forever, nor shall anyone snatch them out of my hand.`
    - **After:**  `they shall never perish—not for all eternity—nor shall anyone snatch them out of my hand.`
18. **`10:30` (`ODV`) — Potential modalism-adjacent over-read (`wholly`)**
    - Stage-1 flag: `wholly one` adds an adverb absent in Greek that can tilt neuter `ἕν` toward collapsing personal distinction.
    - Greek: `Ἐγὼ καὶ ὁ Πατὴρ ἕν ἐσμεν.` (neuter `ἕν`, plural `ἐσμεν`).
    - **Before:** `The Father and I are wholly one.’`
    - **After:**  `The Father and I are one.’`

### `JHN 14`
19. **`14:7` (`OLV` & `ODV`) — Ungrammatical mixed conditional**
    - Stage-1 flag: `If you had come to know me, you will know...` reads like a tense error in English.
    - Greek: `Εἰ ἐγνώκειτέ με, καὶ τὸν Πατέρα μου γνώσεσθε` (rare SR-GNT mixed condition: pluperfect protasis + future indicative apodosis pivoting from past shortcoming to confident promise; vs. Byz `ἐγνώκειτε ἄν`).
    - **OLV Before:** `If you had come to know me, you will know my Father also;`
    - **OLV After:**  `If you had come to know me—you will know my Father also;`
    - **ODV Before:** `If you had really come to know me, you will come to know my Father as well.`
    - **ODV After:**  `If you had really come to know me—yet you will come to know my Father as well.`

### `JHN 17`
20. **`17:8` (`OLV` & `ODV`) — Broken missing verb (`OLV`) & spacing typo (`ODV`)**
    - Stage-1 flag: `OLV` leaves `—truly, that I came forth from you—` syntactically stranded without a verb; `ODV` has missing space `you,and`.
    - Greek: `καὶ αὐτοὶ ἔλαβον, ἀληθῶς ὅτι παρὰ σοῦ ἐξῆλθον, καὶ ἐπίστευσαν...` (SR-GNT omits Byz `καὶ ἔγνωσαν`; `ἔλαβον` governs both the words and the acceptance).
    - **OLV Before:**
      ```
      and they themselves welcomed them—truly, that I came forth from you—
      and they believed that you sent me.
      ```
    - **OLV After:**
      ```
      and they themselves welcomed them,
      truly accepting that I came forth from you,
      and they believed that you sent me.
      ```
    - **ODV Before:** `came forth from you,and believed`
    - **ODV After:**  `came forth from you, and believed`

---

## Part 2: Cleared Stage-1 Flags (Verified Faithful to SR-GNT & Glossary — No Edit)

These items caught my eye blindly in Stage 1, but Stage-2 Greek/glossary verification confirmed they are **accurate, intentional, or locked**:

- **`1:1–2` (`ODV` `fully God`, `OLV` `This One`)**: Faithful qualitative Colwell construction (`Θεὸς ἦν ὁ λόγος`) and emphatic masculine `Οὗτος`.
- **`1:3–4` (enjambed punctuation)**: Matches pre-Nicene SR-GNT punctuation (`VAR-1.3-4`: stop after `οὐδὲ ἕν`).
- **`1:13` (`a husband’s will`)**: Matches specific `ἀνδρός` (vs. generic `ἄνθρωπος`).
- **`1:14, 1:17` (`OLV` `grace and faithfulness`)**: Locked in `glossary.json` #19 (`grace and faithfulness [truth]`).
- **`1:15` (`has cried aloud`; `for he was first, before me`)**: Matches perfect `κέκραγεν` and `πρῶτός μου ἦν` (superlative + genitive of comparison).
- **`1:18` (`he himself made him known`)**: Matches resumptive `ἐκεῖνος` + `ἐξηγήσατο` (`VAR-1.18`: `μονογενὴς Θεός`).
- **`1:29` (`he saw Jesus`), `1:33` (`he himself... He`), `1:39` (`tenth` hour), `1:41` (`first`), `1:51` (`you all`)**: Clear in context and faithful to SR-GNT (`πρῶτον`, `2S` → `2P`).
- **`3:6` (`ODV` `shares the Spirit’s own life`)**: Valid idiomatic rendering preventing immaterial/ghost misreading while honoring `σάρξ` vs. `πνεῦμα`.
- **`3:12–13, 3:15` (`may in him have eternal life`)**: Preserves SR-GNT `ἐν αὐτῷ ἔχῃ` (`VAR-3.15`).
- **`3:16, 3:18, 3:36` (`trusts`/`trusting`)**: Permitted alternate under locked `glossary.json` #8 (`believe / trust`).
- **`3:19` (`for evil were their works`)**: Matches fronted predicate `πονηρά`; dignified literary cadence.
- **`3:25` (`a certain Jew`)**: Correct `glossary.json` #21 register 1 (individual, not official authority).
- **`6:2, 6:8, 6:10, 6:14` (`the signs`, plural)**: Faithful to SR-GNT `ἃ ἐποίησεν σημεῖα` (`𝔓⁷⁵, B`); `ἄνδρες` vs. `ἄνθρωποι` distinction preserved.
- **`6:20, 8:24, 8:58` (`I am`)**: Locked absolute `ἐγώ εἰμι` (`glossary.json` #28).
- **`6:28–29` (`ODV` `the one work God asks of you`)**: Accurately defines the work as trusting (`πιστεύητε`), zero works-righteousness.
- **`6:32–33` (`is giving`; `the one descending`)**: Preserves present `δίδωσιν` vs. perfect `δέδωκεν` and masculine double entendre `ὁ καταβαίνων`.
- **`6:39` (`raise it up`)**: Preserves collective neuter `πᾶν ... αὐτό`.
- **`6:50–51, 6:54–58` (`feeds upon` vs. `eats`)**: Accurately reflects Johannine `τρώγω` vs. `ἐσθίω` shift and causal `διά` + accusative.
- **`6:68, 6:70` (`a devil`)**: Anarthrous `διάβολος`; Peter's fronted `Ῥήματα` justified.
- **`8:1–11` (`[[...]]`)**: Properly double-bracketed Byzantine Pericope Adulterae; `8:12` `to them` matches SR-GNT `αὐτοῖς` (referring to 7:52).
- **`8:16–17, 8:25, 8:30–31, 8:34, 8:38, 8:44, 8:56–57`**: `8:31` dative `believed him` vs. `8:30` `believe in him` preserved; `8:44` `held his footing` captures `οὐκ ἔστηκεν`; `8:57` matches SR-GNT `Ἀβραὰμ ἑώρακας`.
- **`10:6, 10:8, 10:16, 10:18, 10:21, 10:24, 10:29, 10:35–36`**: `10:8` keeps SR-GNT `πρὸ ἐμοῦ`; `10:16` keeps plural `γενήσονται`; `10:18` keeps dramatic aorist `ἦρεν`; `10:29` follows SR-GNT (`VAR-10.29`).
- **`14:1–2, 14:10, 14:12, 14:14, 14:16–17, 14:23, 14:26, 14:28`**: `14:1` preserves ind./impv. ambiguity; `14:2` keeps SR-GNT `ὅτι` (`for`); `14:16` locks `Advocate` / `Advocate and Helper`; `14:17` keeps SR-GNT present `ἐστίν` (`is within you`, vs. Byz `ἔσται`); `14:23` echoes `14:2` (`μονή`/`μοναί`); `14:28` matches SR-GNT `my Father`.
- **`17:2` (`you may grant eternal life`)**: **Crucial Stage-2 catch!** Blindly looked like a referent error (`you` instead of `he`), but SR-GNT reads 2nd-person singular subjunctive **`δῷς`** (`Aor-Act-Subj-2S`, Father as subject — vs. Byz `δώσει`)! Correctly kept as `you`.
- **`17:3–5, 17:10–12, 17:14–15, 17:18–24, 17:26`**: Preserves `γινώσκωσι` (present), `τελειώσας` (aor. ptc.), `εἶχον` (impf.), `ᾧ δέδωκάς μοι` (`VAR-17.11`), `πιστευόντων` (present ptc.), `πιστεύῃ` (present subj.), and `ὃ δέδωκάς μοι` (collective neuter).

---

## Part 3: Cross-Chapter Check & Hard-Gate Verification

- **Hard gates across all 7 chapters:** Zero single `[...]` brackets in `OLV`/`ODV`, zero straight ASCII quotes, 100% balanced curly quotes, zero double spaces, zero remaining punctuation-spacing typos (only `17:8` `ODV` `you,and` found and fixed), clean-room original English.
- **Cross-chapter `Ἰουδαῖοι` scan (Ch. 1–21 `OLV`):** `6:41` and `6:52` were the **only 2** official-leadership instances in the entire Gospel that drifted from `the Judean authorities` to `the Jewish leaders` (now harmonized: **33/33** consistent).
- **Cross-chapter note (outside Pass C scope):** `JHN 4:14` (`never thirst forever` / `never be thirsty again forever`) and `JHN 11:26` (`never die forever`) show the same `οὐ μὴ ... εἰς τὸν αἰῶνα` phrasing seen in `8:51–52` and `10:28` — recommended for a quick follow-up harmonization pass if desired.
- **`export_nt.audit_chapter` final verification:**
  - `JHN 01`: 0 errors, 0 warnings
  - `JHN 03`: 0 errors, 0 warnings
  - `JHN 06`: 0 errors, 0 warnings
  - `JHN 08`: 0 errors, 0 warnings
  - `JHN 10`: 0 errors, 0 warnings
  - `JHN 14`: 0 errors, 0 warnings
  - `JHN 17`: 0 errors, 0 warnings
