# Romans 1–8 (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/ROM/ch_01.json` through `ch_08.json` (`225` verses across 8 chapters; `0` poetry verses; `0` `byzantine_only` verses).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_01.json`–`ch_08.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `5f0a23bb46d26ae6f3ef820a083efdcabf965c4598f1c3709b7310bd1462cce8` |
| **After** | `5f0a23bb46d26ae6f3ef820a083efdcabf965c4598f1c3709b7310bd1462cce8` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | vs. OLV | `;` Before→After | `—` Before→After | `>=32w` Sents | Ratio Range |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ROM 1** | 32 | 710 | 814 | **637** | −177 (−21.7%) | −73 | 1 → **0** | 18 → **0** | 4 → **0** | 0.84–1.90 |
| **ROM 2** | 29 | 627 | 711 | **544** | −167 (−23.5%) | −83 | 5 → **0** | 14 → **0** | 0 → **0** | 0.71–1.67 |
| **ROM 3** | 31 | 584 | 680 | **515** | −165 (−24.3%) | −69 | 4 → **0** | 13 → **0** | 2 → **0** | 0.78–1.88 |
| **ROM 4** | 25 | 591 | 685 | **492** | −193 (−28.2%) | −99 | 1 → **0** | 15 → **0** | 5 → **0** | 0.89–1.62 |
| **ROM 5** | 21 | 523 | 628 | **452** | −176 (−28.0%) | −71 | 1 → **0** | 3 → **1*** | 6 → **0** | 0.87–1.36 |
| **ROM 6** | 23 | 522 | 614 | **428** | −186 (−30.3%) | −94 | 2 → **0** | 4 → **0** | 5 → **0** | 0.76–1.57 |
| **ROM 7** | 25 | 666 | 764 | **511** | −253 (−33.1%) | −155 | 3 → **0** | 11 → **0** | 4 → **0** | 0.86–1.40 |
| **ROM 8** | 39 | 918 | 1,144 | **806** | −338 (−29.5%) | −112 | 8 → **0** | 15 → **0** | 13 → **0** | 0.76–2.00 |
| **TOTAL** | **225** | **5,141** | **6,040** | **4,385** | **−1,655 (−27.4%)** | **−756** | **25 → 0** | **93 → 1*** | **39 → 0** | **0.71–2.00** |

*\*The single remaining em-dash is intentional at **Rom 5:12**, marking Paul’s well-known grammatical anacoluthon (broken sentence before the digression of vv. 13–17), aligned with the verse’s `exegetical_note`.*

- **ODV vs. OLV shift:** From **+899 words bloated** above `OLV` to **−756 words tighter** than `OLV`.
- **Word-to-Greek ratio range (all 225 verses):** `0.71` (`2:11`) to `2.00` (`8:25`) — strictly inside `[0.65, 2.85]`.

---

## 3. Notable Before / After Samples & Accuracy Fixes

- **Rom 1:5 (Restoring plural `ἐλάβομεν`):**
  - *Before:* Through him God granted me the grace of being an apostle, so that people from every nation would respond with the obedience that comes from faith, all for the honor of his name—
  - *After:* Through him we received grace and apostleship to bring all nations to the obedience of faith, for his name’s honor.
- **Rom 1:8 (Restoring `κόσμῳ` over `empire`):**
  - *Before:* First, let me thank my God through Jesus Christ for every one of you, because news of your faith is spreading everywhere across the empire.
  - *After:* First, I thank my God through Jesus Christ for all of you, because your faith is talked about across the whole world.
- **Rom 3:25 (Clarifying `διὰ τῆς πίστεως ἐν τῷ αὐτοῦ αἵματι` syntax):**
  - *Before:* God openly presented Christ as the place of atonement—the true mercy seat—effective through faith by his shed blood. God did this to prove his own righteousness, since he had left past sins unpunished
  - *After:* God put Christ forward as a place of atonement by his blood, through faith. He did this to show his righteousness, because he passed over earlier sins
- **Rom 4:16 (Splitting 49-word period while preserving `πάντων ἡμῶν`):**
  - *Before:* That is why the promise rests entirely on faith: so that it flows from pure grace and stands completely guaranteed for all of Abraham’s descendants—not only for those who have the Law, but also for everyone who shares the faith of Abraham, the spiritual father of us all.
  - *After:* That’s why the promise rests on faith, so it depends on grace and stays guaranteed to all Abraham’s offspring. This includes not just those under the Law, but everyone who shares Abraham’s faith. He is the father of us all.
- **Rom 5:15 (Splitting 51-word period & restoring `ἡ δωρεά`):**
  - *Before:* Yet God’s gracious gift is on an altogether greater scale than Adam’s failure! For if the failure of that one man brought death to the many, how much more abundantly have God’s grace and the gift given through the grace of the one man Jesus Christ poured out for the many!
  - *After:* Yet the free gift isn’t like the trespass. If the many died through one man’s trespass, how much more did God’s grace overflow! That gift came through the grace of the one man, Jesus Christ, to the many.
- **Rom 8:3 (Splitting 51-word sentence & removing padding):**
  - *Before:* For what the Law could never accomplish—handicapped as it was by our weak flesh—God himself carried out. By sending his own Son in the likeness of our sinful humanity and as a sacrifice to deal with sin, God pronounced the sentence of condemnation against sin right inside human flesh,
  - *After:* What the Law could not do, weakened as it was by the flesh, God did. He sent his own Son in the likeness of sinful flesh and as a sin offering, and condemned sin in the flesh.
- **Rom 8:11 (Splitting 42-word sentence & preserving `ἐκ νεκρῶν` twice):**
  - *Before:* And if the Spirit of the God who raised Jesus from the dead dwells inside you, then the very God who raised Christ Jesus from the dead will also breathe resurrection life into your mortal bodies through his Spirit living within you.
  - *After:* Does the Spirit of the One who raised Jesus from the dead dwell in you? Then he who raised Christ Jesus from the dead will also give life to your mortal bodies through his Spirit living in you.
- **Rom 8:26 (Restoring `τί` = `what` vs. `how`):**
  - *Before:* In the same way, the Spirit steps in beside us to shoulder our weakness. We do not even know what we ought to pray for as we should, yet the Spirit himself pleads earnestly on our behalf with wordless groans.
  - *After:* In the same way, the Spirit helps us in our weakness. We do not know what we ought to pray for, yet the Spirit himself pleads for us with wordless groans.
- **Rom 8:38–39 (Dignified, uncontracted climax, smoothed opener & removed em-dash):**
  - *Before (8:38):* For I stand completely convinced that neither death nor life, neither angels nor cosmic rulers, neither anything happening now nor anything the future could hold, nor any hostile powers,
  - *After (8:38):* I am convinced that neither death nor life, neither angels nor rulers, neither things present nor things to come, nor powers,
  - *After (8:39):* neither height nor depth, nor any other created thing, will be able to separate us from the love of God in Christ Jesus our Lord.

---

## 4. Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **Rom 1:4** | appointed Son of God in power | ὁρισθέντος Υἱοῦ Θεοῦ ἐν δυνάμει | declared / designated Son of God with power | `ὁρίζω` can mean either royal installation/appointment or public declaration/vindication at the resurrection. |
| **Rom 1:17** | from faith to faith | ἐκ πίστεως εἰς πίστιν | by faith from start to finish / from God’s faithfulness to human faith | Compact Pauline idiom permitting progressive faith, exclusive faith, or divine faithfulness eliciting human trust. |
| **Rom 3:22, 26** | faith in Jesus Christ / faith in Jesus | διὰ πίστεως Ἰησοῦ Χριστοῦ / ἐκ πίστεως Ἰησοῦ | the faithfulness of Jesus Christ / Jesus | Classic objective vs. subjective genitive debate; `ODV` follows the objective reading alongside the chapter’s `exegetical_note`. |
| **Rom 3:25** | place of atonement | ἱλαστήριον | propitiation / mercy seat / atoning sacrifice | Renders LXX כַּפֹּרֶת (Exod 25:17, Yom Kippur lid of the Ark) while also evoking Greco-Roman propitiation/expiation. |
| **Rom 5:1** | let’s have peace with God | ἔχωμεν εἰρήνην πρὸς τὸν Θεόν | we have peace with God | SR-GNT adopts the strongly attested hortatory subjunctive `ἔχωμεν`; later/Byzantine witnesses read indicative `ἔχομεν`. |
| **Rom 5:12** | because all sinned— | ἐφʼ ᾧ πάντες ἥμαρτον— | in whom all sinned / with the result that all sinned | Crucial syntax in hamartiology: causal (‘because’), locative (`in whom`, Latin *in quo*), or consecutive (‘so that’). Dash retains Paul’s anacoluthon. |
| **Rom 7:14–25** | I’m made of flesh… I don’t understand what I do | ἐγὼ δὲ σάρκινός εἰμι… ὃ γὰρ κατεργάζομαι οὐ γινώσκω | (representative) humanity under the Law / Paul’s own Christian struggle | Present-tense `ἐγώ` intentionally preserved neutrally without forcing an interpretation (Israel/Adam under Law, pre-Christian self, or ongoing Christian tension). |
| **Rom 8:2** | freed you | ἠλευθέρωσέν σε | freed us / freed me | SR-GNT reads second-person singular `σε` (direct address); other manuscripts read `με` (‘me’) or `ἡμᾶς` (‘us’). |
| **Rom 8:28** | God works all things together for good | πάντα συνεργεῖ ὁ Θεὸς εἰς ἀγαθόν | all things work together for good / the Spirit works all things together | SR-GNT includes explicit subject `ὁ Θεός`; the Byzantine Majority Text omits it, leaving `πάντα` as subject. |

---

## 5. Verifier & Gate Results

Executed `export_nt.audit_chapter("ROM", ch, src, tr)` plus structural, typographical, and Unicode checks across all 8 chapters:

```text
Ch 1: v=32 | OLV=710 | ODV 814->637 (-177, -21.7%, vs OLV -73) | ; 1->0 | — 18->0 | >=32w 4->0 | ratio=0.84-1.90 | errs=0 warns=0
Ch 2: v=29 | OLV=627 | ODV 711->544 (-167, -23.5%, vs OLV -83) | ; 5->0 | — 14->0 | >=32w 0->0 | ratio=0.71-1.67 | errs=0 warns=0
Ch 3: v=31 | OLV=584 | ODV 680->515 (-165, -24.3%, vs OLV -69) | ; 4->0 | — 13->0 | >=32w 2->0 | ratio=0.78-1.88 | errs=0 warns=0
Ch 4: v=25 | OLV=591 | ODV 685->492 (-193, -28.2%, vs OLV -99) | ; 1->0 | — 15->0 | >=32w 5->0 | ratio=0.89-1.62 | errs=0 warns=0
Ch 5: v=21 | OLV=523 | ODV 628->452 (-176, -28.0%, vs OLV -71) | ; 1->0 | — 3->1 | >=32w 6->0 | ratio=0.87-1.36 | errs=0 warns=0
Ch 6: v=23 | OLV=522 | ODV 614->428 (-186, -30.3%, vs OLV -94) | ; 2->0 | — 4->0 | >=32w 5->0 | ratio=0.76-1.57 | errs=0 warns=0
Ch 7: v=25 | OLV=666 | ODV 764->511 (-253, -33.1%, vs OLV -155) | ; 3->0 | — 11->0 | >=32w 4->0 | ratio=0.86-1.40 | errs=0 warns=0
Ch 8: v=39 | OLV=918 | ODV 1144->806 (-338, -29.5%, vs OLV -112) | ; 8->0 | — 15->0 | >=32w 13->0 | ratio=0.76-2.00 | errs=0 warns=0

TOTAL: v=225 | OLV=5141 | ODV 6040->4385 (-1655, -27.4%, vs OLV -756) | ; 25->0 | — 93->1 | >=32w 39->0
RATIO RANGE: 0.71 (2:11) to 2.00 (8:25)
SHA256 BEFORE: 5f0a23bb46d26ae6f3ef820a083efdcabf965c4598f1c3709b7310bd1462cce8
SHA256 AFTER : 5f0a23bb46d26ae6f3ef820a083efdcabf965c4598f1c3709b7310bd1462cce8
SHA256 MATCH : True
ISSUES: 0
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 8 chapters.
- **Poetry line counts (`\n`):** N/A (`0` `is_poetry: true` verses in ROM 1–8).
- **Text-critical brackets (`[[...]]`):** N/A (`0` `byzantine_only` / `omitted_both` verses in ROM 1–8).
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across every chapter (including multi-verse OT quotes at `3:10–18` and `4:7–8`); zero straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** Zero single brackets `[...]`, zero markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Glossary locks:** All `PAULINE_glossary.json` locks (`righteousness of God` / `right standing with God`, `justified`/`justify`, `faith`/`trust`, `flesh`, `redemption`, `reconciliation`, `grace`, `Spirit`, `brothers and sisters`, `Abba`, `adoption as God’s children`, `the Law`, `good news`, `God’s holy people`, `slave`, `Gentiles`, `peace`, `patient endurance`, `glory`) preserved faithfully.
- **Contractions & voice:** Restrained, natural curly-apostrophe (`’`) contractions in Paul’s conversational/diatribe voice; uncontracted dignity preserved in OT citations (`1:17`, `2:6`, `2:24`, `3:4`, `3:10–18`, `4:3`, `4:7–8`, `4:9`, `4:17–18`, `4:22–23`, `7:7`, `8:36`) and the solemn climax of Rom 8:31–39.
