# OT Batch H24 — `ODV` (`dynamic`) Polish Audit: Esther 1–10

- **Scope:** `json/ot/EST/ch_01.json` through `ch_10.json` (`10` chapters, `167` verses)
- **Field Modified:** Top-level `dynamic` string on verse objects ONLY
- **Division Glossary:** `reader\data\HISTORICAL_glossary.json`
- **Source Hebrew:** `data\ot\EST\ch_01.json`–`ch_10.json`

---

## 1. Before / After Non-`dynamic` SHA-256

Computed over canonicalized JSON (`sort_keys=True, ensure_ascii=False`) of all non-`dynamic` fields across `ch_01.json`–`ch_10.json`:

| State | SHA-256 |
|---|---|
| **Before** | `cf255711bf8a927f3a3399297d044a6c17adf05a72bebbc5ab9221fdcf8a3dc3` |
| **After** | `cf255711bf8a927f3a3399297d044a6c17adf05a72bebbc5ab9221fdcf8a3dc3` |
| **Match** | **100% IDENTICAL** |

---

## 2. Per-Chapter Quantitative Metrics

| Ch | Verses | OLV | ODV Before | ODV After | Δ vs OLV | Δ vs ODV Before | `;` | `—` | `>=32w` | `shall` | `LORD` | Ratio Min–Max | `audit_ot_chapter` (E/W) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 22 | 657 | 650 | 563 | -14.3% | -13.4% | 0 → 0 | 4 → 0 | 5 → 0 | 0 | 0 | 1.25–2.27 | 0 / 0 |
| 2 | 23 | 781 | 726 | 604 | -22.7% | -16.8% | 0 → 0 | 11 → 0 | 7 → 0 | 0 | 0 | 1.03–2.00 | 0 / 0 |
| 3 | 15 | 540 | 504 | 441 | -18.3% | -12.5% | 0 → 0 | 6 → 0 | 3 → 0 | 0 | 0 | 0.95–2.06 | 0 / 0 |
| 4 | 17 | 464 | 493 | 416 | -10.3% | -15.6% | 0 → 0 | 0 → 0 | 3 → 0 | 0 | 0 | 1.00–2.15 | 0 / 0 |
| 5 | 14 | 435 | 424 | 371 | -14.7% | -12.5% | 0 → 0 | 4 → 0 | 2 → 0 | 0 | 0 | 1.06–2.07 | 0 / 0 |
| 6 | 14 | 435 | 436 | 384 | -11.7% | -11.9% | 0 → 0 | 1 → 0 | 3 → 0* | 0 | 0 | 1.24–1.76 | 0 / 0 |
| 7 | 10 | 318 | 334 | 286 | -10.1% | -14.4% | 0 → 0 | 5 → 0 | 2 → 0 | 0 | 0 | 1.18–2.17 | 0 / 0 |
| 8 | 17 | 630 | 598 | 510 | -19.0% | -14.7% | 0 → 0 | 6 → 0 | 6 → 0 | 0 | 0 | 1.18–1.78 | 0 / 0 |
| 9 | 32 | 968 | 920 | 805 | -16.8% | -12.5% | 2 → 0 | 9 → 0 | 9 → 0 | 0 | 0 | 1.00–2.18 | 0 / 0 |
| 10 | 3 | 96 | 96 | 89 | -7.3% | -7.3% | 0 → 0 | 0 → 0 | 1 → 0 | 0 | 0 | 1.62–2.06 | 0 / 0 |
| **TOT** | **167** | **5,324** | **5,181** | **4,469** | **-16.1%** | **-13.7%** | **2 → 0** | **46 → 0** | **41 → 0*** | **0** | **0** | **0.95–2.27** | **0 / 0** |

*\*Measured with quote-aware sentence boundary splitting (handles closing `.”`/`?”`/`!”`).*

---

## 3. Notable Before / After Samples

- **EST 1:19** (royal decree counsel — stiff `Therefore,` removed, 37w sentence broken into three crisp directives):
  - **Before:** “Therefore, if it pleases the king, let him issue a royal decree and have it written into the laws of Persia and Media, which can never be repealed, forbidding Vashti from ever entering King Ahasuerus’s presence again. And let the king give her royal crown to someone better than she.”
  - **After:** “If it pleases the king, let him issue a royal decree written into the laws of Persia and Media, which cannot be repealed. Ban Vashti from ever appearing before King Ahasuerus again. Give her royal position to someone better than she.”

- **EST 1:22** (Charter §4.2 gender fidelity — explicit `every man` restored for `כָל־אִישׁ`, 34w sentence split):
  - **Before:** “He dispatched royal letters to every province of the empire, written in each province’s script and each people’s language, decreeing that every husband should rule his own household and speak his own native tongue.”
  - **After:** “He sent letters to every province in its own script and to every people in its own language. Each decreed that every man should rule his own household and speak his own people’s tongue.”

- **EST 3:12** (imperial edict dispatch — 42w sentence split into four brisk, dignified sentences):
  - **Before:** “On the thirteenth day of the first month, the royal scribes were summoned and wrote out Haman’s exact orders to the king’s satraps, the governors of every province, and the officials of every people, using each province’s script and each people’s language. The edict was issued in the name of King Ahasuerus and sealed with his signet ring.”
  - **After:** “On the thirteenth day of the first month, the king’s scribes were summoned. They wrote out Haman’s orders to the satraps, the provincial governors, and the officials of every people. Each province received its own script and each people its own language. The edict bore King Ahasuerus’s name and signet seal.”

- **EST 4:14** (Mordecai’s pivotal speech — stiff `For ` removed while keeping every iconic beat vivid and faithful):
  - **Before:** “For if you stay silent at this moment, relief and deliverance will arise for the Jews from another place, while you and your father’s family will perish. Yet who knows whether you reached the throne for this very moment?””
  - **After:** “If you stay silent at this hour, relief and deliverance will arise for the Jews from another place, while you and your father’s house will perish. Who knows whether you reached the throne for just such a time as this?””

- **EST 4:16** (Esther’s resolve — trimmed filler without weakening solemn rhythm):
  - **Before:** ““Go and assemble all the Jews living in Susa, and fast for me. Do not eat or drink anything for three days, night or day. My attendants and I will fast just as you do. After that, I will go to the king, even though it violates the law. And if I perish, I perish.””
  - **After:** ““Go, gather all the Jews in Susa, and fast for me. Do not eat or drink for three days, night or day. My attendants and I will fast as well. Then I will go in to the king, contrary to the law. If I perish, I perish.””

- **EST 6:9** (ironic court refrain tightened to `the man the king delights to honor`, matching `חָפֵץ בִּיקָרוֹ` across vv. 6, 7, 9, 11):
  - **Before:** “Then let the robe and the horse be entrusted to one of the king’s highest-ranking nobles. Have them dress the man the king truly wants to honor, lead him on horseback through the city square, and shout before him, ‘This is what is done for the man the king truly wants to honor!’””
  - **After:** “Hand the robe and horse to one of the king’s highest nobles. Let them dress the man the king delights to honor and lead him on horseback through the city square. Have them shout ahead, ‘This is what is done for the man the king delights to honor!’””

- **EST 9:28** (Purim charter — semicolon eliminated, long 39w sentence split into two clean sentences):
  - **Before:** “These days were to be remembered and celebrated in every generation, by every family, in every province and city; these days of Purim must never disappear from among the Jews, nor may their memory ever fade from their descendants.”
  - **After:** “These days were to be remembered and kept in every generation, family, province, and city. The days of Purim must never vanish among the Jews, nor may their memory fade from their descendants.”

- **EST 10:2** (closing royal annals citation — 39w question split cleanly while preserving `הֲלוֹא־הֵם כְּתוּבִים`):
  - **Before:** “Are not all the deeds of his power and might, along with the full account of the high honor to which the king promoted Mordecai, recorded in the Book of the Chronicles of the Kings of Media and Persia?”
  - **After:** “What of all his acts of power and might, and the full account of Mordecai’s greatness to which the king promoted him? Are they not written in the Book of the Chronicles of the Kings of Media and Persia?”

---

## 4. Verifier & Gate Results

- **`export_bible.audit_ot_chapter("EST", ch, src, tr)` (chs 1–10):** **PASS — `0` errors, `0` warnings** on every chapter.
- **`verify_historical.py EST` (whole-book check):** **PERFECT — `0` errors, `0` warnings** (`10` chapters, `167` verses, `auditor_model: 10/10`, `H3068=0, H3069=0 | OAV YHWH=0, OLV Yahweh=0, ODV Yahweh=0`, `Poetry: 0/0`, `Sheol: 0/0`, `Skin-disease: 0/0`, `K/Q noted: 11/11 (12 pairs)`).
- **Divine Name Lock:** **PASS** (`0` `H3068`/`H3069` in MT; `0` `Yahweh`, `0` `God`, `0` `LORD` injected in `ODV`).
- **Archaic `\bshall\b`:** `0`.
- **Stiff Bible-ese openers (`For `, `Therefore,`, `Behold,`, `Now it came to pass`, `And it happened that`, `Indeed,`, `Moreover,`, `Thus says`, `Thus the `):** `0`.
- **Filler intensifiers (`completely`, `utterly`, `actually`, `every single`, `vast`, `relentlessly`, `profoundly`, `deeply`):** `0`.
- **Contractions:** `3` verses (`1:17` `wouldn’t`; `4:13` `Don’t`; `5:12` `didn’t`, `I’m`), ALL strictly inside conversational human dialogue (`dq_depth > 0`); **0** in unquoted narrative prose, **0** in royal decrees/edicts, legal formulas, or official proclamations.
- **Poetry `\n` Parity:** N/A (`0` `is_poetry: true` verses in Esther).
- **Curly Quote Balance (outer `“ ”`, nested `‘ ’`):** **0** imbalances.
- **Straight ASCII quotes (`'`/`"`):** `0`.
- **Single brackets (`[...]`):** `0`.
- **Markdown italics (`*`/`_`):** `0`.
- **Unicode NFC Clean:** `100%` (`0` non-NFC verses).
- **OT Ratio Band `[0.85, 4.20]`:** **`0.95–2.27`** (strictly inside bounds; `9:21` raised from transient `0.83` to `1.00`).
- **Historical Glossary & Charter §4.2 Locks Preserved:** `king`, `reign`, `kingdom`, `throne`, `official`, `satrap`, `governor`, `decree`/`law`, `lot` (`Pur`), `peace`/`welfare`; `1:22` (`every man`), `9:4` (`the man Mordecai`), `5:14`/`7:9` (`seventy-five feet high` matching `5:14` note).

---

## Notable Alternative Renderings

| Verse | Current ODV | Hebrew | Plausible Alternative | Note |
|---|---|---|---|---|
| EST 1:10 | eunuchs | הַסָּרִיסִים | court officials | `סָרִיס` (H5631) spans both palace officials and castrated attendants; `eunuchs` is standard in Persian harem contexts. |
| EST 2:6 | His forefather had been exiled | אֲשֶׁר הָגְלָה | who had been exiled | Hebrew 3ms `אֲשֶׁר` syntactically links to Kish (great-grandfather) or to Mordecai collectively; `forefather` resolves chronology (matching `EST 2:6` note). |
| EST 2:23 | impaled on a pole | וַיִּתָּלוּ ... עַל עֵץ | hanged on a tree / gallows | `עֵץ` (H6086) literally denotes wood/pole; Achaemenid Persian execution characteristically employed impalement rather than noose hanging. |
| EST 4:14 | relief and deliverance will arise ... from another place | רֶוַח וְהַצָּלָה יַעֲמוֹד ... מִמָּקוֹם אַחֵר | help and rescue will come from elsewhere | Famous oblique hint at hidden providence (`מָקוֹם` later becomes a rabbinic epithet for God); kept deliberately veiled in `EST`. |
| EST 5:14 | seventy-five feet high | גָּבֹהַּ חֲמִשִּׁים אַמָּה | fifty cubits high | Dynamic unit conversion (~23 m); explicitly harmonized with `exegetical_note` at `EST 5:14`. |
| EST 8:17 | professed to be Jews | מִתְיַהֲדִים | became Jews / converted to Judaism | Hapax Hithpael participle (`יָהַד`, H3054); spans outward alignment/sympathy (fear-motivated) through full proselytism (cf. LXX `περιετέμοντο`). |
| EST 9:30 | He sent letters | וַיִּשְׁלַח סְפָרִים | Mordecai sent letters / Letters were sent | Singular `וַיִּשְׁלַח` follows joint subject Esther + Mordecai (v. 29) and can be read as Mordecai or impersonal passive; note Swete LXX omits v. 30. |
| EST 10:1 | imposed tribute | וַיָּשֶׂם ... מַס | imposed forced labor | Earlier books use `מַס` (H4522) for corvée labor (1 Kgs 5:27), while post-exilic LBH uses it for fiscal tribute/taxation. |

---

## Note-vs.-ODV Flags

None. All `exegetical_note` commentary referencing wording or translation decisions (`EST 2:6` clarifying `forefather` vs. literal syntax, `EST 5:14` `seventy-five feet`, `EST 9:30` `words of peace and truth`, `EST 9:31` `fasts and lamentation`, `EST 10:1` Qere `Ahasuerus` and `tribute`, `EST 10:3` `kinsmen` and `descendants`, plus all 11 K/Q verses) aligns with the polished `ODV` text.
