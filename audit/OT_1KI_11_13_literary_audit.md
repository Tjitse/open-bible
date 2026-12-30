# Pass 2B Literary, Register & Clean-Room Audit — 1 Kings (`1KI`) 11–13

> **Scope:** `110` verses (`ch_11.json`–`ch_13.json`) — Solomon’s fall (`11`), the kingdom split & golden calves (`12`), and the man of God from Judah (`13`).
> **Governance:** `CHARTER.md` v2.0. Only `translations/ot/1KI/ch_11..13.json` were modified (plus this report). `auditor_model` remains `""` for Pass 3 stamping.

## 1. Summary of Surgical Edits

- **Total edited:** **49 verses** (**59 tier fields**) across chapters 11–13.
- **OLV `behold` eliminations:** **6 / 6** cleared (`11:31`, `12:28`, `13:1`, `13:2`, `13:3`, `13:25`).
- **Register separation (`OLV` vs. `ODV` similarity ≥ 0.80):** reduced from **29** verse pairs to **11**.
- **`H3068` exact catch & fix:** Caught an unintended extra `Yahweh` introduced in `11:9` `ODV` (`11` vs. `10`) and replaced it with `he`, restoring exact `H3068` parity (`10 / 6 / 18` = `34×` across all 3 tiers).

| Chapter | Verses Edited | Tier Fields Edited | Key Literary / Clean-Room Highlights |
|---:|---:|---:|---|
| **11** | 14 | 19 | `11:31` removed `OLV` `behold` + `for thus says`; `11:4, 6` broke stale `wholly` / `in the sight of`; `11:9` fixed `H3068` count + sharpened `OLV`/`ODV` separation; `11:13, 14, 21, 23, 26, 27, 30, 36, 38, 43` broke `sure house`, `slept with his fathers`, `lifted up his hand`, and elevated `OLV` rhythm (`enduring house`, `rested with his fathers`, `opponent` in `ODV`). |
| **12** | 16 | 20 | **`12:16`** poetic secession cry elevated in `OLV` and `ODV` at exact **`(6, 6, 6)`** lines, breaking KJV/ESV/NIV echoes while keeping `inheritance`, `tents`, and MT `רְאֵה` (`see to`); `12:28` removed `OLV` `behold` + `O Israel`; `12:4, 5, 8, 10, 11, 12, 13, 14, 15` sharpened Rehoboam’s counsel dialogue (`abandoned`, `lashed`); `12:19, 22, 23, 24, 31` broke `come to pass`, `thus says`, and high `OLV`/`ODV` overlap. |
| **13** | 19 | 20 | `13:1, 2, 3, 25` removed all 4 `OLV` `behold` occurrences and `thus says`; `13:6` removed `I pray`; `13:11, 25` replaced `dwelt` with `lived`; `13:21` replaced `thus says` with `Yahweh declares`; `13:30` kept `Alas` in `OLV` and moved `ODV` to `Oh, my brother!`; `13:32` removed `shall surely come to pass`; `13:8, 12, 13, 16, 19, 20, 27, 28, 29, 31` separated `OLV`/`ODV` registers cleanly. |

## 2. Elevated Poetic Secession Cry (`12:16` — Exact `6 / 6 / 6` Lines)

- **`OAV` (`6` lines — unchanged):** hyper-literal concordant witness.
- **`OLV` (`6` lines):**
  > When all Israel saw that the king would not heed them, the people gave the king their answer:
  > “What share do we hold in David?
  > No inheritance in Jesse’s son!
  > Home to your tents, Israel!
  > Now see to your own house, David!”
  > So Israel withdrew to their tents.
- **`ODV` (`6` lines):**
  > When all Israel saw that the king refused to listen to them, they sent back this reply:
  > “What part is ours in David?
  > We claim no inheritance in the son of Jesse!
  > Go back to your tents, Israel!
  > Now take care of your own house, David!”
  > So the Israelites headed back to their tents.

## 3. Verification & Hard-Lock Audit

| Check | Status | Verified Result |
|---|---|---|
| `export_bible.audit_ot_chapter('1KI', 11..13)` | PASS | `11 ([], [])`, `12 ([], [])`, `13 ([], [])` (`0` errors, `0` warnings) |
| `H3068` counts (`YHWH` / `Yahweh` / `Yahweh`) | PASS | ch 11 `(10, 10, 10)`, ch 12 `(6, 6, 6)`, ch 13 `(18, 18, 18)` — `0` all-caps `LORD` |
| `12:16` poetry & prose newline gate | PASS | `12:16` `is_poetry: true`, `(6, 6, 6)` lines; other `109` vv `is_poetry: false`, `0` `\n` |
| Register bans (`OLV` `behold`, `ODV` `shall`, contractions, `[...]`) | PASS | `0` violations across all `110` verses |
| Typography & public note hygiene | PASS | `0` ASCII quotes, balanced curly quotes, `0` stray `*`/`_`, `0` doubled words, `0` internal filenames/raw tags |
| Pass 2A locks | PASS | `11:39` `Because of this` (`ODV`); `12:24` `3 Kgs 12:24a–z` (note); `12:30` `the one calf` (`ODV`); `12:32` `went-up upon the altar` (`OAV`); `13:33` `a priest` (`OLV`); `13:34` `This matter became the sin of the house of Jeroboam` (`ODV`) |
| `K/Q` (`12:3, 7, 12, 21, 33`) & `6Q4` bounds | PASS | `5/5` Qere followed with `Ketiv`+`Qere` noted; `6Q4` bounded to `12:28–31`; `0` `4Q54`/`5Q2` |
| `auditor_model` | PASS | `""` across `ch_11..13.json` |
