# Pass 2A Exegetical Fidelity & Apparatus Audit — 1 Chronicles (`1CH`) Chapters 4–6

- **Scope:** `1CH 4–6` (`150` prose verses, `1,555` WLC tokens — Milestone H4)
- **Target Files Audited & Surgically Patched (not stamped; `auditor_model` remains `""`):**
  - `translations/ot/1CH/ch_04.json` (`43` vv, `475` tok)
  - `translations/ot/1CH/ch_05.json` (`41` vv, `451` tok)
  - `translations/ot/1CH/ch_06.json` (`66` vv, `629` tok)
- **Sources Verified Against:** `data/ot/1CH/ch_04..06.json`, `sources/morphhb/wlc/1Chr.xml`, `sources/LXX-Swete-1930/00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`, `data/ot/1CH/brief_1CH.md`, `data/ot/glossary_historical.json`.
- **Verdict:** **PASS** — `export_bible.audit_ot_chapter` returns `([], [])` on all 3 chapters; `5` source-verified surgical edits applied across `3` files (`4:17`, `5:9`, `6:21`, `6:47`, `6:56`).

---

## 1. Quantitative & Structural Locks

| Check | `ch 4` | `ch 5` | `ch 6` | Total / Status |
|---|---:|---:|---:|---|
| Verses (MT) | `43` | `41` | `66` | `150` **PASS** |
| WLC Tokens | `475` | `451` | `629` | `1,555` **PASS** |
| `is_paragraph_start` | `7` (`1,3,13,15,19,24,28`) | `9` (`1,3,11,14,18,23,27,29,30`) | `18` (`1,14,16,29,33,35,39,42,45–48,51,55–57,59,62`) | `34` **PASS** |
| `H3068` (`YHWH`/`Yahweh`) | `0` | `1` (`5:41`) | `2` (`6:16, 17`) | `3` (zero `LORD`) **PASS** |
| `H430` (`אֱלֹהִים`) | `2` (`4:10` 2×) | `6` (`5:20,22,25[3×],26`) | `2` (`6:33, 34`) | `10` **PASS** |
| `H136` / `H3069` | `0` / `0` | `0` / `0` | `0` / `0` | `0` / `0` **PASS** |
| Prose lock (`is_poetry: false`, `0` `\n`) | `43/43` | `41/41` | `66/66` | `150/150` (incl. `4:9–10`) **PASS** |
| `Ketiv/Qere` (v/p) | `3/3` (`7, 20, 41`) | `0/0` | `2/2` (`11, 20`) | `5/5` **PASS** |
| `H4054` `מִגְרָשׁ` (*pasturelands*) | `0` | `1` (`5:16`) | `42` (`6:40–66`) | `43` (zero *suburbs*) **PASS** |
| `x-paseq` notes matched | `2` (`4:41, 42`) | `2` (`5:14, 26`) | `0` | `4/4` **PASS** |
| Short vv (`<= 4` tok) ratio `[0.85, 4.20]` | `4:29, 30` (`1.67–3.00`) | — | `6:10, 38` (`1.50–2.00`) | `4/4` **PASS** |
| `export_bible.audit_ot_chapter` | `([], [])` | `([], [])` | `([], [])` | **PASS** |
| `auditor_model` | `""` | `""` | `""` | Unstamped for Pass 3 **PASS** |

---

## 2. Itemized Surgical Edits Applied

| Ref | File & Field | Before | After | Source Rationale |
|---|---|---|---|---|
| **`1CH 4:17`** | `ch_04.json` · `analytical` | `And [the] sons [son] of Ezrah:` | `And [the] son [sons] of Ezrah:` | WLC reads singular construct `וּבֶן־עֶזְרָה` (*and son of Ezrah*). `OAV` literal-first convention places singular `son` outside brackets and harmonized plural `[sons]` inside. |
| **`1CH 5:9`** | `ch_05.json` · `exegetical_note` | `word-division note on לְבוֹא (preposition לְ + Qal infinitive construct of בּוֹא H935, ‘to the entering/entrance of,’ ...)` | `word-division note on לְ/ב֣וֹא (divided prefix לְ + Qal infinitive construct of בּוֹא H935, vs. undivided לְב֣וֹא, ‘to the entering/entrance of,’ ...)` | Documents the exact WLC exegetical note contrast (`לְ/ב֣וֹא` vs. undivided `לְב֣וֹא` in `1Chr.xml`). |
| **`1CH 6:21`** | `ch_06.json` · `exegetical_note` | `Continues Heman’s ascending 22-generation genealogy` | `Continues Heman’s ascending 23-name genealogy (22 generations from Israel)` | `6:18–23` contains **23 names** inclusive (Heman → Israel; `22` father-son links / `22` names to Levi), harmonizing with the inclusive name counts in `6:25` (`15`) and `6:30` (`14`). |
| **`1CH 6:47`** | `ch_06.json` · `dynamic` | `The Gershonite clans received thirteen towns` | `The Gershomite clans received thirteen towns` | MT spells `גֵרְשׁוֹם` (*Gershom*, H1647) in `6:1, 2, 5, 28, 47, 56` (vs. `גֵּרְשׁוֹן` only in `5:27`); aligns `ODV` with `OAV`/`OLV` and `6:2, 5, 28`. |
| **`1CH 6:56`** | `ch_06.json` · `dynamic` | `The Gershonites received the following towns` | `The Gershomites received the following towns` | Same MT `גֵּרְשׁוֹם` consistency; also aligns `ODV` with `6:56`’s own `exegetical_note` (`Gershomite`). |

---

## 3. Verified Specialized Apparatus & Text-Critical Checks

- **Masoretic *Ketiv/Qere* (`5/5` pairs — primary tiers follow *Qere*; notes cite both):**
  - `4:7`: `יצחר` / `וְצֹחַר` (*Zohar*) — **PASS**
  - `4:20`: `ותולון` / `וְתִילוֹן` (*Tilon*) — **PASS**
  - `4:41`: `המעינים` / `הַמְּעוּנִים` (*Meunites*) — **PASS**
  - `6:11` (EV `6:26`): `בנו` / `בְּנֵי` (*sons of Elkanah*) — **PASS**
  - `6:20` (EV `6:35`): `ציף` / `צוּף` (*Zuph*) — **PASS**
- **Swete `LXX-B` (`1 Paralipomena`) Shifts & Omissions (verified directly against `00-Swete_versification.csv` & `01-Swete_word_with_punctuations.csv`):**
  - `4:26`: Correctly documents omission of `חַמּוּאֵל בְּנוֹ זַכּוּר בְּנוֹ` (Swete reads only `Σεμεεὶ υἱὸς αὐτοῦ.`) — **PASS**
  - `5:27–41` (= EV/Swete `6:1–15`): Zero false "missing from Greek" claims; every note cites its true aligned Swete `6:1–15` verse — **PASS**
  - `6:1–66` (= EV/Swete `6:16–81`, `−15` JSON shift): Zero mispaired Greek citations; **every** quoted Greek span matches the true shifted Swete CSV text (incl. `6:56` `τὰ περιπόλια`; `6:52` normalizes Swete CSV typo `φυγαδευτρηίων` → `φυγαδευτηρίων`) — **PASS**
  - `6:58` (= EV/Swete `6:73`): Explicitly flagged as **genuinely blank** in Codex Vaticanus (`Swete 6:73` is `''`, while `Swete 6:72` inserts `Δαβώρ`) — **PASS**
- **Lexical Traps, Theology & Counts:**
  - `4:9–10` Jabez wordplay: `עֹצֶב` (`H6090`, *pain*) & `עָצַב` (`H6087`, *cause pain*), zero *idol*/*shape* in primary tiers, elliptical optative `אִם־בָּרֵךְ תְּבָרֲכֵנִי`, strictly prose — **PASS**
  - `5:1` `H2490` `חָלַל` = *defiled*; `5:22` `H2491` `חֲלָלִים` = *slain*; `5:25` `H4603` `מָעַל` = *unfaithfulness* + plural *gods* — **PASS**
  - All automated OSHB gloss traps overridden (`H1004` *house/guild/clan*, `H5921` *on/upon/over/against*, `H7218` *head/chief*, `H4057` *wilderness*, `H5387` *chieftain*, `H8096` *Shimei*, `H8480` *Tahath*, `H1410` *Gad*, `H836` *Asher*, `H1316` *Bashan*, `H1053` *Beth-shemesh*, `H1032` *Beth-horon*, `H6943` *Kedesh*, `H7216` *Ramoth*).
  - All Strong's `H####` tags cited in notes verified directly against `data/ot/1CH/ch_04..06.json` (`0` erroneous citations).
  - Town & leader subtotals verified: `4:28–31` (`13`), `4:32` (`5`), `4:34–37` (`13`), `5:30–40` (`22` names), `6:42–45` (`11` itemized vs `13`), `6:56–61` (`13`), `6:62–66` (`10` itemized vs `12`).
- **Qumran / DSS Bounds:** `0` DSS witness citations across all `150` verses (`v. 1` of each chapter includes only the accurate transparency statement: *“No Qumran Dead Sea Scrolls fragments survive for 1 Chronicles.”*) — **PASS**
- **Note & Formatting Hygiene:** `0` straight ASCII quotes, `100%` balanced curly quotes, `0` single `[...]` in `OLV`/`ODV`, `0` stray markdown italics, `0` internal filenames (`brief_*.md`, `CHARTER.md`, `*.xml`), `0` raw XML/OSHB tags (`HV*`, `HTa`, `Sp2fs`, `AUDIT`, `glossary #`, `offset`, `has_lxx_text`, `x-paseq`, `exegesis`, `n="1"`, `KJV:`) — **PASS**

## 4. Verification Summary & Pass 3 Notes

- Minor stylistic/interpretive note for Pass 3 awareness (no Pass 2A edit forced): `4:17–18` `ODV` harmonizes the famously transposed Bithiah clause (`“Mered’s Egyptian wife”` in `4:17b`; `“The children named earlier”` in `4:18b`), while `OAV`/`OLV` strictly follow MT clause order and both `exegetical_note` entries explain the crux transparently.
- Verification script confirmed `export_bible.audit_ot_chapter("1CH", ch, src, tr) == ([], [])` for `ch = 4, 5, 6` and `100%` pass on all custom Pass 2A lock checks.
