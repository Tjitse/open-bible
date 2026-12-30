# Batch B07: John 1–7 (`ODV` / `dynamic`) Prose Polish Audit Report

**Scope:** `json/nt/JHN/ch_01.json` through `ch_07.json` (`337` verses across 7 chapters; `15` poetry verses in Ch. 1; `2` Byzantine-only bracketed verses: `5:4`, `7:53`).  
**Preservation Guarantee:** **ONLY** the `dynamic` field was modified. Every other field (`analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, `byzantine_only`, metadata) is byte-for-byte unchanged.

---

## 1. Byte-Exact Non-`dynamic` SHA-256 Verification

| Snapshot | SHA-256 (`ch_01.json`–`ch_07.json`, all non-`dynamic` fields) |
| :--- | :--- |
| **Before** | `a00246a3bb0969ac1504fcb249b616be239e799c22569b5d733d88381cbb3dab` |
| **After** | `a00246a3bb0969ac1504fcb249b616be239e799c22569b5d733d88381cbb3dab` |
| **Status** | **100% IDENTICAL** |

---

## 2. Quantitative Metrics (Before vs. After)

| Chapter | Verses | OLV Words | ODV Before | ODV After | Delta | `;` Before→After | `—` Before→After | `>=32w` Sents |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **JHN 1** | 51 | 1,037 | 1,128 | **942** | −186 (−16.5%) | 7 → **0** | 15 → **0** | 3 → **0** |
| **JHN 2** | 25 | 512 | 547 | **433** | −114 (−20.8%) | 2 → **0** | 0 → **0** | 2 → **0** |
| **JHN 3** | 36 | 813 | 864 | **673** | −191 (−22.1%) | 4 → **0** | 3 → **0** | 5 → **0** |
| **JHN 4** | 54 | 1,149 | 1,180 | **887** | −293 (−24.8%) | 2 → **0** | 11 → **0** | 7 → **0** |
| **JHN 5** | 47 | 1,055 | 1,115 | **889** | −226 (−20.3%) | 5 → **0** | 10 → **0** | 4 → **0** |
| **JHN 6** | 71 | 1,492 | 1,606 | **1,266** | −340 (−21.2%) | 2 → **0** | 11 → **0** | 7 → **0** |
| **JHN 7** | 53 | 1,095 | 1,134 | **870** | −264 (−23.3%) | 4 → **0** | 13 → **0** | 4 → **0** |
| **TOTAL** | **337** | **7,153** | **7,574** | **5,960** | **−1,614 (−21.3%)** | **26 → 0** | **63 → 0** | **32 → 0** |

- **ODV vs. OLV shift:** From **+421 words bloated** above OLV to **−1,193 words tighter** than OLV.
- **Word-to-Greek ratio range (all 337 verses):** `0.66` (`4:14`) to `1.90` (`5:27`) — strictly inside `[0.65, 2.85]`.
- **Poetry line-break restoration:** In `JHN 1`, all `15` `is_poetry: true` verses (`1:1–5, 9–14, 16–18, 23`) previously had `0` line breaks in `dynamic`; all **15/15** now match `literary` line count exactly.

---

## 3. Notable Before / After Samples

- **John 1:1, 14, 18 (Prologue poetry restored, uncontracted, tight & glossary-locked):**
  - *Before (1:14):* And the Word became mortal human flesh and made his home right among us. We ourselves witnessed his radiant glory—the radiant glory of the Father’s one and only, overflowing with unfailing grace and truth.
  - *After (1:14):* `The Word became mortal human flesh\nand made his home among us.\nWe witnessed his radiant glory,\nthe glory of the Father’s one and only,\nfull of unfailing grace and truth.`
  - *Before (1:18):* No one has ever seen God; yet the one and only—himself God, who lives in the Father’s closest embrace—has revealed him fully.
  - *After (1:18):* `No one has ever seen God.\nThe one and only, who is God,\nwho lives in the Father’s closest embrace,\nhas revealed him fully.`
- **John 1:41–42 (Removed inline interpretive glosses while keeping Greek meaning crisp):**
  - *Before (1:41):* The very first thing Andrew did was to find his own brother Simon and tell him, ‘We have found the Messiah!’ (that is, translated, ‘Christ,’ the Anointed One).
  - *After (1:41):* First he found his brother Simon and told him, ‘We’ve found the Messiah!’ (that is, ‘Christ’).
- **John 2:10 (Split 36-word sentence, eliminated semicolon, natural dialogue contraction):**
  - *Before:* and said to him, ‘Every host serves his finest wine first, and brings out the cheaper wine only after the guests have had plenty to drink; yet you have kept the finest wine until now!’
  - *After:* and said, ‘Everyone serves the best wine first. After guests have drunk plenty, they bring out the cheaper kind. But you’ve saved the best wine until now!’
- **John 3:16 (Removed `For` opener and padded doublets, split clean):**
  - *Before:* For God loved the world so profoundly, and in this very way, that he gave his one and only Son, so that everyone who puts their trust in him might not perish, but instead possess eternal life.
  - *After:* God loved the world in this way: he gave his one and only Son, so that everyone who puts their trust in him will not perish, but have eternal life.
- **John 4:10 (Split/tightened 37-word sentence, eliminated em-dash, natural contractions):**
  - *Before:* Jesus answered her, ‘If you only knew God’s generous gift, and who it is saying to you, “Please give me a drink,” you would have asked him instead—and he would have given you living water.’
  - *After:* Jesus answered, ‘If you knew God’s gift, and who’s saying, “Give me a drink,” you’d have asked him, and he’d have given you living water.’
- **John 5:18 (Split 42-word sentence, removed em-dash, kept `Jewish religious leaders` lock):**
  - *Before:* Because of this, the Jewish religious leaders tried all the harder to have him killed—not only because he was breaking the Sabbath, but because he was even calling God his very own Father, placing himself on an equal footing with God.
  - *After:* Because of this, the Jewish religious leaders tried even harder to kill him. He not only broke the Sabbath, he even called God his own Father, making himself equal with God.
- **John 6:26–27 (Tightened bread-of-life dialogue, removed em-dash and padding):**
  - *Before (6:27):* Work instead for the food that lasts into eternal life—the food the Son of Man will give you, for God the Father has placed his own seal of approval upon him.’
  - *After (6:27):* Don’t work for food that spoils. Work for food that remains for eternal life. The Son of Man will give it to you, because God the Father has put his seal on him.’
- **John 7:37–39 (Eliminated em-dashes, aligned `rivers of living water`, split 33w sentence):**
  - *Before (7:39):* He said this about the Spirit, whom those who put their trust in him were going to receive—for the Spirit had not yet been given, because Jesus had not yet been glorified.
  - *After (7:39):* He meant the Spirit, whom those who trusted in him would receive. The Spirit had not yet been given, because Jesus had not yet been glorified.
- **John 7:48–49 (Trimmed added `Not one!` expansion and smoothed cadence):**
  - *Before (7:48–49):* ‘Have any of the rulers or the Pharisees put their trust in him? Not one! / No—only this ignorant mob that knows nothing of the Law, and they are under a curse!’
  - *After (7:48–49):* ‘Have any of the rulers or Pharisees put their trust in him? / No, just this crowd that doesn’t know the Law. They’re cursed!’

---

## 4. Verifier & Gate Results

Executed `export_nt.audit_chapter("JHN", ch, src, tr)` plus structural, poetry, quote-balance, glossary-lock, and prose-hygiene checks across all 7 chapters:

```text
NON-DYNAMIC SHA256: a00246a3bb0969ac1504fcb249b616be239e799c22569b5d733d88381cbb3dab
Ch 1: v=51 poetry=15 OLV=1037 ODV=942 (diff -95) | ;=0 —=0 >=32w=0 | audit: e=0 w=0 | quotes: ‘0 “0 qi=0
Ch 2: v=25 poetry=0 OLV=512 ODV=433 (diff -79) | ;=0 —=0 >=32w=0 | audit: e=0 w=0 | quotes: ‘0 “0 qi=0
Ch 3: v=36 poetry=0 OLV=813 ODV=673 (diff -140) | ;=0 —=0 >=32w=0 | audit: e=0 w=0 | quotes: ‘0 “0 qi=0
Ch 4: v=54 poetry=0 OLV=1149 ODV=887 (diff -262) | ;=0 —=0 >=32w=0 | audit: e=0 w=0 | quotes: ‘0 “0 qi=0
Ch 5: v=47 poetry=0 OLV=1055 ODV=889 (diff -166) | ;=0 —=0 >=32w=0 | audit: e=0 w=0 | quotes: ‘0 “0 qi=0
Ch 6: v=71 poetry=0 OLV=1492 ODV=1266 (diff -226) | ;=0 —=0 >=32w=0 | audit: e=0 w=0 | quotes: ‘0 “0 qi=0
Ch 7: v=53 poetry=0 OLV=1095 ODV=870 (diff -225) | ;=0 —=0 >=32w=0 | audit: e=0 w=0 | quotes: ‘0 “0 qi=0
TOTAL: {'v': 337, 'poetry': 15, 'olv': 7153, 'odv': 5960, 'semi': 0, 'emdash': 0, 'long32': 0}
RATIO MIN: 0.66 (4:14)  MAX: 1.90 (5:27)
GLOSSARY LOCKS CHECK: PASS
```

- **`export_nt.audit_chapter`:** `errs=[], warns=[]` on all 7 chapters.
- **Poetry line counts (`\n`):** 15/15 `is_poetry: true` verses in Ch. 1 match `literary` exactly.
- **Byzantine-only brackets (`[[...]]`):** Preserved on `JHN 5:4` and `JHN 7:53`.
- **Curly quotes (`‘ ’` outer, `“ ”` nested):** 100% balanced across all 7 chapters; `0` straight ASCII quotes (`'`, `"`).
- **Formatting & encoding:** `0` single brackets `[...]`, `0` markdown italics (`*`, `_`), 100% Unicode NFC clean.
- **Stiff openers & contractions:** `0` stiff openers (`For `, `Therefore`, `Behold`, `Indeed,`); `0` contractions in narrative prose or `1:1–18` prologue poetry / `1:23` OT quote; natural curly-apostrophe (`’`) contractions applied in spoken dialogue.
- **Glossary locks:** Verified `PASS` against `JHN_glossary.json` (`Word`, `very beginning`, `already existed`, `true life`, `mastered`, `true and genuine`, `right and standing`, `children of God`, `mortal human flesh`, `made his home`, `radiant glory`, `one and only`, `unfailing grace and truth`, `closest embrace`, `revealed him fully`, `eyewitness testimony`, `Jewish religious leaders`, `Lamb of God`, `I tell you the solemn truth`, `Son of Man`, `Son of God`, `miraculous signs`, `temple courts`, `from above`, `lifted up`, `eternal life`, `appointed hour`, `I am`, `dearly loves`, `festival`, `glorified`).

---

## Notable Alternative Renderings

| Verse | Current ODV/Rendering | Greek | Plausible Alternative | Note |
| :--- | :--- | :--- | :--- | :--- |
| **John 1:3–4** | `What has come into existence / had true life in him` | `ὃ γέγονεν / Ἐν αὐτῷ ζωὴ ἦν` | End v. 3 after `came into existence.` and begin v. 4 `In him was true life` | Early manuscripts lack punctuation; both groupings are grammatically viable. ODV keeps the OLV/SR-GNT break placing `ὃ γέγονεν` with v. 4. |
| **John 1:5** | `mastered it` | `οὐ κατέλαβεν` | `understood it` / `grasped it` | Classic Johannine double entendre (`καταλαμβάνω`): hostile conquering (cf. 12:35) vs. mental comprehension. |
| **John 1:18** | `The one and only, who is God` | `μονογενὴς Θεὸς` | `the one and only Son` (`μονογενὴς υἱός`) | Early Alexandrian witnesses (𝔓66, 𝔓75, א*, B) read `God`; later Byzantine witnesses read `Son`. ODV follows SR-GNT. |
| **John 3:3, 7** | `born from above` | `γεννηθῇ ἄνωθεν` | `born again` | `ἄνωθεν` means both ‘from heaven/above’ (cf. 3:31; 19:11) and ‘anew/again’. Nicodemus hears the temporal sense while Jesus intends heavenly origin. |
| **John 5:2** | `Bethsaida` | `Βηθσαϊδά` | `Bethesda` / `Bethzatha` | Major place-name variant across early MSS; SR-GNT prints `Βηθσαϊδά` while traditional Byzantine/TR texts print `Βηθεσδά`. |
| **John 6:54** | `feeds on my flesh` | `Ὁ τρώγων μου τὴν σάρκα` | `chews / eats my flesh` | John shifts from `ἐσθίω` (vv. 49–53) to tactile `τρώγω` (vv. 54–58) to sharpen the physical realism of eating. |
| **John 7:37–38** | `‘If anyone’s thirsty, come to me and drink! / Whoever puts their trust in me... “from deep within them.”’` | `πινέτω. Ὁ πιστεύων εἰς ἐμέ ... κοιλίας αὐτοῦ` | `‘...and let whoever trusts in me drink.’ As Scripture says, ‘Rivers of living water will flow from deep within him [Christ].’` | Punctuation determines whether the living-water rivers flow from the believer (traditional eastern/western reading) or from Christ himself (early western reading). |
| **John 5:4; 7:53** | `[[...]]` | *(Byzantine-only)* | Omitted entirely from main text | Absent from earliest Alexandrian witnesses (𝔓66, 𝔓75, א, B); retained in double brackets per edition policy. |
