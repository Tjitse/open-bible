# Open Bible Translation Charter (v2.1 — 66-Book Old & New Testament)

## 1. Mission & Clean-Room Open-Source Commitment
This project produces a transparent, reproducible, multi-tier English Bible translation directly from **open-license ancient language manuscripts, morphological parse trees, and public-domain lexicons**, released freely for unrestricted global reuse, adaptation, liturgy, software integration, and scholarly peer review.

### Clean-Room Source Provenance
To ensure the resulting text is 100% unencumbered by modern commercial Bible or academic apparatus copyrights, **only public-domain or permissively licensed sources** are permitted in the pipeline:

#### Old Testament (Hebrew & Aramaic — 39 Books)
- **Hebrew/Aramaic Base Text Tradition:** **Masoretic Text (MT)** via the public-domain **Westminster Leningrad Codex (WLC)** digitized by the Westminster Hebrew Institute / tanach.us and morphologically tagged in the **Open Scriptures Hebrew Bible (`openscriptures/morphhb`, CC BY 4.0)**.
- **Secondary Ancient Witnesses (Apparatus & Cross-Check):** Public-domain **Septuagint (LXX)** edited by **Henry Barclay Swete (1909–1930, Cambridge University Press)**, plus verified citations of **Dead Sea Scrolls (Qumran / DSS)** biblical fragments and the **Samaritan Pentateuch (SP)** where extant.
- **Lexical Authorities:** Public-domain **Brown–Driver–Briggs Hebrew and English Lexicon (BDB, 1906)** and **Strong’s Hebrew Dictionary (1894)** structured via **`openscriptures/HebrewLexicon` (CC BY 4.0)**.

#### New Testament (Koine Greek — 27 Books)
- **Greek Base Text Tradition:** Earliest-manuscript critical consensus aligned with the open-license **Statistical Restoration Greek New Testament (SR-GNT, CC BY 4.0)** and early Alexandrian/papyri witnesses ($\mathfrak{P}^{66}$, $\mathfrak{P}^{75}$, $\aleph$ Codex Sinaiticus, B Codex Vaticanus), cross-checked against public-domain critical editions (Westcott-Hort 1881, Tischendorf 8th ed.) and the public-domain **Byzantine Majority Text (Robinson-Pierpont)**.
- **Lexical & Grammatical Authorities:** Public-domain and open-license lexicons including **Liddell-Scott-Jones (LSJ)**, **G. Abbott-Smith (*Manual Greek Lexicon of the New Testament*, 1922)**, **Thayer (1889)**, and **STEPBible TBESG (CC BY 4.0)**.

#### Prohibited Inputs
No proprietary text or apparatus from copyrighted translations (e.g., ESV, NIV, NASB, NRSV, NLT, CSB, NJPS) or copyrighted lexicons/editions (e.g., BDAG, HALOT, NA28 apparatus prose, BHS/BHQ apparatus prose) is copied or ingested.

---

## 2. Three-Tier Synchronized Translation Architecture
Rather than forcing a false compromise between word-for-word transparency and natural English readability, the pipeline generates **three synchronized tiers** from the same underlying Greek token, morphology, and lexical dataset:

### Tier 1: Open Analytical Version (`OAV` — Hyper-Literal / Study)
- **Objective:** Maximum structural transparency into Koine Greek syntax, verbal aspect, and lexical roots.
- **Rules:**
  1. Preserve Greek clause structure, participles, conjunctions (*kai*, *de*, *oun*, *gar*), and demonstratives (*houtos*, *ekeinos*) wherever English grammar permits.
  2. Distinguish Greek verbal aspect and tense-forms consistently:
     - Imperfect (*ēn* in 1:1–2) rendered to reflect continuous/stative background existence vs. Aorist (*egeneto* in 1:3, 1:6, 1:14) rendered as eventive ("came to be" / "became").
     - Historical presents (*legei*, *blepei*, *erchetai*) preserved or marked transparently.
     - Perfect tense-forms (*gegonen*, *heōraken*, *memartyrēken*) rendered to show completed action with continuing present state/effect.
  3. Bracket implied English words `[thus]` that have no direct Greek lexical counterpart.
  4. **Literal Gender Fidelity:** Never neutralize gendered Hebrew, Aramaic, or Greek language where the original text is not gender-neutral (see §4.2).

### Tier 2: Open Literary Version (`OLV` — Literary Formal Equivalence)
- **Objective:** Dignified, cadenced, speakable English prose and poetry that stays faithful to Greek word-level nuance and imagery without wooden syntax.
- **Rules:**
  1. Maintain formal equivalence at the phrase and clause level while following natural English cadence suitable for public reading and close literary study.
  2. Retain concrete biblical metaphors (e.g., "pitched his dwelling" / flesh/glory imagery in 1:14; "bosom/side of the Father" in 1:18) supported by full lexical footnotes.
  3. Render Greek poetic/chiastic structures (such as the Prologue hymn in 1:1–18) with rhythmic lineation.
  4. In narrative books (the Gospels and Acts), render Greek historical-present narrative verbs (*legei*, *erchetai*, *agousin*) into natural English past tense (*said*, *came*, *led*), reserving historical presents strictly for `OAV` (timeless citations such as *"Scripture says"* or *"Isaiah says"* remain present tense).
  5. Never use single square brackets `[...]` inside `OLV` or `ODV` (reserve `[...]` strictly for `OAV` supplied words and `[[ ... ]]` exclusively for text-critical disputed passages, whole or partial verses).
  6. **Literal Gender Fidelity:** Never neutralize gendered Hebrew, Aramaic, or Greek language where the original text is not gender-neutral (see §4.2).

### Tier 3: Open Dynamic Version (`ODV` — Contemporary Idiomatic)
- **Objective:** Immediate clarity and natural contemporary English flow, conveying the communicative force and thought-for-thought meaning an ancient Greek hearer understood.
- **Rules:**
  1. Unpack dense Greek genitives, idioms, and double entendres into clear, vivid modern English while anchoring shifts in the exegetical apparatus.
  2. Smooth Semitic-Greek discourse markers (*kai egeneto*, *apekrithē kai eipen* — "answered and said") into natural conversational transitions.
  3. Never flatten theological depth into slang; preserve reverence and precision through clear contemporary diction.
  4. **Idiomatic Boundary on Gender & Ambiguous Terms:** `ODV` may retain idiomatic *“brothers and sisters”* (mixed-audience `ἀδελφοί`) and *“ancestors”* (`πατέρες`/`אָבוֹת`), **except** it must preserve original masculine wording on explicit `ἀνήρ`/`ἄνδρες`, legal `υἱοθεσία` (*“adoption as sons”*) and Pauline filial heirship passages, and fixed masculine idioms (*“Son of Man”*, *“man of God”*, *“faithful men”* in `2TI 2:2`). Ambiguous `διάκονος` is rendered *“servant”* in all three tiers (see §4.2).

---

## 3. Textual Criticism Protocol
1. **Primary Base Text:** Earliest extant witnesses—principally Bodmer Papyri **$\mathfrak{P}^{66}$** (c. 200 CE) and **$\mathfrak{P}^{75}$** (c. 175–225 CE), **Codex Sinaiticus ($\aleph$, 01)**, and **Codex Vaticanus (B, 03)**.
2. **Variant Transparency:** Every significant divergence involving the **Byzantine Majority Text ($\mathfrak{M}$)**, **Western witnesses (D, Old Latin)**, **Old Syriac**, or early papyri splits (such as **John 1:3–4**, **1:18**, **1:28**, **1:34**, **1:41**, **1:42**, and **1:51**) is documented in the open JSON/Markdown/USFM apparatus with:
   - Exact Greek variant readings
   - Principal manuscript witnesses and approximate dates
   - Plain-English translation of each variant
   - Transcriptional & intrinsic rationale for the base reading

---

## 4. Lexical Locking & Theological Vocabulary Policy

### 4.1 Locked Lexemes & Accuracy
- Recurring Johannine keywords (*logos*, *archē*, *zōē*, *phōs*, *skotia*, *katalambanō*, *skēnoō*, *monogenēs*, *charis*, *alētheia*, *kosmos*, *pisteuō*, *martyria*, *exēgeomai*) are locked in `data/glossary_johannine.json`.
- Where traditional English renderings obscure 1st-century Koine lexical meaning (e.g., rendering *monogenēs* as "only begotten" from *gennaō* rather than "one-and-only / unique in kind" from *genos*), the main tiers use accurate lexical renderings while the apparatus explicitly explains both the etymology and historical translation tradition.

### 4.2 Gender Fidelity & `διάκονος` Policy
1. **`OAV` & `OLV` Literal Gender Preservation:** Neither `OAV` nor `OLV` may neutralize gendered Hebrew, Aramaic, or Greek language where the original text is not gender-neutral:
   - `ἀδελφός`/`ἀδελφοί` and Heb. `אָח`/`אַחִים` → **`brother`/`brothers`** (never adding *“and sisters”* unless `ἀδελφή`/`ἀδελφαί`/`אָחוֹת` appears in the source text).
   - `υἱός`/`υἱοί`/`υἱοθεσία` and Heb. `בֵּן`/`בָּנִים` → **`son`/`sons`/`adoption as sons`** (never *“children”* or *“sons and daughters”* unless `τέκνον`/`παιδίον`/`θυγάτηρ`/`יֶלֶד`/`טַף`/`בַּת` is present).
   - `πατήρ`/`πατέρες` and Heb. `אָב`/`אָבוֹת` → **`father`/`fathers`** (never *“ancestors”* or *“forefathers”* in `OAV` or `OLV`).
2. **Explicit Male `ἀνήρ`/`ἄνδρες` & Fixed Idioms (All Three Tiers):** Preserve male gender wherever Greek uses explicit `ἀνήρ`/`ἄνδρες` across `OAV`, `OLV`, and `ODV` (never neutralizing `ἄνδρες ἀδελφοί` to *“Brothers and sisters”*). Lexically generic `ἄνθρωπος` (*human*/*person*/*people*/*humanity*) remains gender-neutral where Koine uses it generically, **except** fixed masculine idioms (*“Son of Man”*, *“man of God”* in `1TI 6:11` & `2TI 3:17`, and *“faithful/trustworthy men”* in `2TI 2:2`), which are preserved across all three tiers.
3. **`ODV` Idiomatic Boundary:** `ODV` may retain idiomatic *“brothers and sisters”* for mixed-congregation `ἀδελφοί` and *“ancestors”* for `πατέρες`/`אָבוֹת`, while preserving masculine wording on explicit `ἀνήρ`/`ἄνδρες`, legal `υἱοθεσία` (*“adoption as sons”*) and Pauline filial heirship (`ROM 8:14–23; 9:4; GAL 3:26; 4:5–7; EPH 1:5`), and the fixed masculine idioms above.
4. **`διάκονος` Ambiguity Rule (All Three Tiers):** Whenever Greek `διάκονος` is ambiguous between general *servant* and the formal church office *deacon* (e.g., Phoebe in `ROM 16:1`), render it **`servant`** across **all three tiers** (`OAV`, `OLV`, `ODV`), noting *deacon* as a lexical alternative in `exegetical_note`. Reserve `deacon`/`deacons` strictly for unambiguous formal-office contexts (`PHP 1:1`, `1TI 3:8`, `1TI 3:12`).

### 4.3 Quotation Consistency Across Testaments
- When a New Testament (or later Old Testament) passage directly quotes an earlier biblical text, the quotation must use the same wording as rendered in the source passage within the same tier (for example, `PSA 2:7`’s *“today I have begotten you”* is preserved identically in `ACT 13:33`, `HEB 1:5`, and `HEB 5:5` across `OAV`, `OLV`, and `ODV`), except where the inspired Greek quote intentionally diverges from the Masoretic Hebrew (following the LXX or apostolic adaptation), which is documented transparently in `exegetical_note`.

---

## 5. Old Testament Governance (Hebrew, Aramaic & Septuagint)

### 5.1 Divine Name Policy (`יהוה` / `H3068`)
- **`OAV` (Open Analytical Version):** Render the Tetragrammaton (`יהוה`) as **`YHWH`**.
- **`OLV` (Open Literary Version) & `ODV` (Open Dynamic Version):** Render `יהוה` as **`Yahweh`** (never replacing it with all-caps `LORD` in the main text).
- **Compound Title `אֲדֹנָי יְהוִה`:** Render `Lord YHWH` in `OAV`, and lock `Sovereign Yahweh` / `Lord Yahweh` consistently per corpus glossary in `OLV`/`ODV`.
- **Transparent Note:** At the first occurrence (`GEN 2:4`), explain the Masoretic *Qere Perpetuum* (`ʾădōnāy`), the traditional small-caps `LORD` convention, and the Septuagint/NT mapping to `Κύριος`.

### 5.2 Masoretic Base Text & Ancient Witness Policy
- **Primary Base Text:** **Masoretic Text (MT)** via the **Westminster Leningrad Codex (WLC)** (`openscriptures/morphhb`).
- **Secondary Witnesses in Apparatus:** Document significant divergences involving the **Dead Sea Scrolls (Qumran / DSS)**, **Septuagint (LXX, Swete 1909–1930)**, and **Samaritan Pentateuch (SP)** in `exegetical_note` fields (including extant scroll bounds — never cite a lacunose manuscript).
- **Double Square Brackets (`[[ ... ]]`):** Reserved strictly for universally recognized textual lacunae or unintelligible corruptions where MT is impossible to translate directly without noting a conjectural/versional reading.
- **Ketiv / Qere:** Primary tiers follow the Masoretic *Qere* (the traditional read text), while the apparatus notes the *Ketiv* (consonantal written form) whenever semantically distinct.

### 5.3 Hebrew & Aramaic Discourse, Verbal & Poetic Rules
1. **Sequential *wayyiqtol*:** Preserve narrative progression naturally (`OAV` marks *And* + past eventive verb; `OLV` keeps dignified connective cadence; `ODV` uses natural English transitions without erasing key discourse pivots).
2. ***Vav*-Disjunctive / Background *qatal*:** Distinguish circumstantial/background clauses (such as `GEN 1:2`) from sequential action verbs rather than flattening them into flat `"and... and..."` chains.
3. **Infinitive Absolute Intensification:** Reflect emphatic Hebrew constructions (e.g., `מוֹת תָּמוּת` in `GEN 2:17`) faithfully in `OAV` (*dying you shall die*) and idiomatically with force in `OLV`/`ODV` (*you shall surely die*).
4. **Wordplay & Concrete Metaphors:** Preserve foundational Hebrew paronomasia (`אָדָם`/`אֲדָמָה`, `אִישׁ`/`אִשָּׁה`, `עֲרוּמִּים`/`עָרוּם`, `שׁוּף`/`שׁוּף`) and concrete imagery in `OAV`/`OLV`, illuminating wordplay transparently in `exegetical_note`.
5. **Poetic Lineation:** Mark poetic passages and divine/human oracle speeches with `is_poetry: true` and explicit `\n` line breaks between bicola/tricola (exported as `\q1`/`\q2` in USFM 3.0).
6. **Clean-Room & Formatting Gates:** Zero single square brackets `[...]` inside `OLV`/`ODV`, zero straight ASCII quotes (`'`/`"`), 100% balanced curly quotes (`‘ ’`/`“ ”`), and zero stray markdown italics inside `exegetical_note`.
