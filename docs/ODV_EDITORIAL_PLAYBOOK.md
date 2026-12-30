# `ODV` (Open Dynamic Version) Editorial Playbook & Lessons Learned

Reference standard for polishing the **`dynamic` (`ODV`)** tier across the Old and New Testaments, distilled from the completed **27-book New Testament `ODV` polish** and subsequent theological, textual, and patristic reviews.

---

## 1. NT `ODV` Benchmark Results (Reference Standard)

| Scope | Chapters / Verses | `OLV` Words | `ODV` Before | `ODV` After | `;` B→A | `—` B→A | `>=32w` Sents B→A |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`MAT 1–28`** | `28` ch / `1,071` vv | `23,071` | `25,447` | **`21,265`** (`−16.4%`) | `120 → 0` | `160 → 1*` | `→ 0` |
| **`MRK–REV`** (`26` books) | `232` ch / `6,891` vv | `155,783` | `170,600` (`+9.5%`) | **`131,912`** (`−15.3%` vs. `OLV`) | `604 → 2*` | `1,740 → 1*` | `720 → 8*` |

*\*Only 2 verbatim semicolons remain inside untouched omitted-both editorial markers (`LUK 17:36`, `ACT 24:7`), 2 intentional em-dashes (`MAT 27:46`, `ROM 5:12` anacoluthon), and 8 long spans inside multi-clause heavenly hymns or nested quotes.*

### NT Post-Polish Adjustments (Now Baked Into This Playbook)
1. **Charter §4.2 Gender Fidelity & `διάκονος` Rule:**
   - Preserve explicit male wording (`אִישׁ`/`גֶּבֶר` *man/men*, *man of God*, `ἀνήρ`/`ἄνδρες`) across all 3 tiers.
   - Preserve legal/covenantal titles (`ISA 7:14` *virgin*, `PSA 2:7` *have begotten you*, Pauline `υἱοθεσία` *adoption as sons*).
   - Render ambiguous `διάκονος` as *servant* in all 3 tiers (`ROM 16:1`); reserve *deacon* strictly for unambiguous formal office (`PHP 1:1`, `1TI 3:8, 10, 12`).
2. **Charter §4.3 Cross-Testament Quotation Consistency:**
   - When the NT directly quotes an OT text, both passages must use the same wording within the same tier (e.g., `PSA 2:7`, `ACT 13:33`, `HEB 1:5`, `HEB 5:5` all read **`“today I have begotten you”`** across all 3 tiers).
3. **Six `ODV`/`OAV` Drifts Fixed (Never Repeat in OT!):**
   - `1CO 15:45` `ODV`: *“life-giving **Spirit**”* → **`“life-giving spirit”`** (do not introduce unwarranted capitalization).
   - `ACT 13:33` `ODV`: *“Today I have **become your Father**”* → **`“Today I have begotten you”`** (do not paraphrase away canonical metaphors).
   - `1TI 2:6` `ODV`: *“ransom **to free everyone**”* → **`“ransom for all”`** (never inject extra verbs implying beyond the source).
   - `TIT 2:11` `ODV`: *“**offering** salvation”* → **`“bringing salvation”`** (never weaken or swap key soteriological verbs).
   - `HEB 2:17` `ODV`: *“**able** to atone”* → **`“to make atonement”`** (never weaken purpose clauses into mere capability).
   - `1CO 6:9` `OAV`: *“passive-male-prostitutes”* → **`“effeminate [passive-partners]”`** (never over-narrow lexical terms).
4. **Early Church Father Textual Corrections (`c. AD 170–200`):**
   - `REV 17:12` restored `οὔπω` (*“have not yet received”*) across all 3 tiers; `LUK 23:34a` restored in `[[...]]`.
5. **Factual Bug & Note-Sync Lessons:**
   - Caught & fixed `ACT 19:40–41` duplicated/bracketed sentence split and 3 note-vs.-`ODV` contradictions (`LUK 14:26`, `ROM 8:14`, `REV 13:8`). **Rule:** if an `exegetical_note` explicitly quotes or describes `ODV` wording, keep `ODV` faithful to it — or flag it in the batch report so notes are synced afterward without breaking non-`dynamic` SHA-256 locks.

---

## 2. Prose Craft Rules for Old Testament `ODV`

1. **Modify `dynamic` ONLY.** Never touch `analytical`, `literary`, `exegetical_note`, `pericopes`, `is_poetry`, or any metadata. Verify **100% identical before/after SHA-256** of all non-`dynamic` fields on every batch.
2. **Cut bloat & padding:** Remove filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`) and redundant doublets so `ODV` is **crisper and tighter than `OLV`** (especially Wisdom `+12.1%`, Minor Prophets `+13.3%`, Major Prophets `+7.8%`!).
3. **Break long sentences:** Split sentences `>= 32` words into crisp, natural modern English sentences (target **0** sentences `>= 32` words; note OT baseline has **`3,009`**!).
4. **Eliminate semicolons & em-dash chains:** Drive `; → 0` (OT baseline: **`4,149`**!) and `— → 0` (OT baseline: **`3,467`**!, keeping an em-dash only for a rare genuine grammatical interruption/anacoluthon).
5. **Smooth Bible-ese:** Replace stiff openings (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says`) with natural modern English flow without losing logical or prophetic punch.
6. **Natural contractions (dialogue ONLY):** Use curly-apostrophe (`’`) contractions (`don’t`, `isn’t`, `won’t`, `can’t`, `we’re`, `you’ll`, `that’s`, `I’m`) in **conversational human dialogue**. Keep **narrative prose**, **poetry/psalms/proverbs**, **legal codes**, **genealogies**, **prayers**, **divine speeches/oracles**, and **covenant formulas** dignified and **uncontracted**.
7. **No inline interpretive glosses:** Never stuff parenthetical explanations into `dynamic`. Log genuinely notable lexical, syntactic, or text-critical alternatives in `## Notable Alternative Renderings` for [`OT_TRANSLATION_ALTERNATIVES.md`](./OT_TRANSLATION_ALTERNATIVES.md).

---

## 3. OT-Specific Technical & Doctrinal Gates (`export_bible.audit_ot_chapter`)

1. **Divine Name Lock (`CHARTER.md` §5.1):** Every verse containing `H3068`/`H3069` (`יהוה`) **MUST** contain **`Yahweh`** in `dynamic`. **NEVER** output all-caps `LORD`.
2. **Word-to-Hebrew-Token Ratio:** Must stay strictly inside **`[0.85, 4.20]`** (`len(val.split()) / max(token_count, 1)`). Watch the **`0.85` floor** on short verses so trimming never drops below `0.85`!
3. **OT Quotation Mark Convention (OPPOSITE of NT!):**
   - **Outer quotes:** **Double curly quotes `“ ”`**
   - **Nested quotes:** **Single curly quotes `‘ ’`**
   - 100% balanced across every chapter; **0** straight ASCII quotes (`'`/`"`), **0** single brackets `[...]` (only `[[...]]` if flagged), **0** markdown italics (`*`/`_`), 100% Unicode NFC clean.
4. **Poetry Lineation Parity:** On every `is_poetry: true` verse, preserve the **exact `\n` line break count** as `literary` (OT baseline already has `0` mismatches — keep it `0`!).
5. **Key Messianic & NT-Quoted OT Anchors (Charter §4.2 & §4.3 — Do NOT Soften/Alter!):**
   - `GEN 1:1–2:4`, `GEN 3:15`, `GEN 15:6`, `EXO 20:1–17`, `LEV 18:22`, `DEU 6:4–5`, `DEU 18:15–18`, `2SA 7:12–16`, `PSA 2:7` (**`have begotten you`**), `PSA 22`, `PSA 51:5/7`, `PSA 110:1, 4`, `ISA 7:14` (**`the virgin`**), `ISA 9:6–7`, `ISA 52:13–53:12`, `JER 31:31–34`, `DAN 7:13–14`, `DAN 9:24–27`, `MIC 5:2`, `HAB 2:4`, `ZEC 12:10`, `MAL 3:1`, `MAL 4:5–6`.
6. **Division Glossaries (`reader/data/`):** Preserve locked terms from `PENTATEUCH_glossary.json`, `HISTORICAL_glossary.json`, `WISDOM_glossary.json`, `MAJOR_PROPHETS_glossary.json`, and `MINOR_PROPHETS_glossary.json`.

---

## 4. OT Execution Rollout Plan (`929` Chapters, `23,213` Verses)

- **Division 1 — Pentateuch** (`GEN`–`DEU`): `187` ch, `5,853` vv, `OLV=145,829`, `ODV=144,650`, `;=680`, `—=828`, `>=32w=702` → `19` batches (`P01`–`P19`)
- **Division 2 — Historical Books** (`JOS`–`EST`): `249` ch, `7,020` vv, `OLV=188,206`, `ODV=188,499`, `;=591`, `—=967`, `>=32w=1,035`
- **Division 3 — Wisdom & Poetry** (`JOB`–`SNG`): `243` ch, `4,851` vv, `OLV=81,740`, `ODV=91,620 (+12.1%)`, `;=1,471`, `—=398`, `>=32w=106`
- **Division 4 — Major Prophets** (`ISA`–`DAN`): `183` ch, `4,439` vv, `OLV=123,057`, `ODV=132,631 (+7.8%)`, `;=1,119`, `—=1,060`, `>=32w=959`
- **Division 5 — Minor Prophets** (`HOS`–`MAL`): `67` ch, `1,050` vv, `OLV=28,219`, `ODV=31,976 (+13.3%)`, `;=288`, `—=214`, `>=32w=207`
