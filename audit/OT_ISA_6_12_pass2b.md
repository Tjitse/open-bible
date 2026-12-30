# Pass 2B Literary / Clean-Room Audit Report — Isaiah (`ISA`) 6–12

- **Scope:** `ISA 6–12` (`7` chapters, `137` verses, `1,786` WLC/OSHB tokens)
- **Auditor:** Pass 2B Literary / Clean-Room Auditor (`auditor_model` intentionally left `""` for Pass 3)
- **Governance:** `CHARTER.md` v2.0, `data/ot/glossary_major_prophets.json`, `data/ot/ISA/brief_ISA.md`
- **Focus:** Clean-room de-echoing of modern commercial phrasings (KJV/ESV/NIV/NRSV/BSB) in `OLV`—especially across iconic **`6:1–8, 7:14, 9:1–6 [EV 9:2–7], 11:1–9, 12:1–6`**—prophetic cadence, internal motif harmonization with `ISA 1–5`, and full preservation of Pass 2A fixes and Hard Locks.

---

## 1. Automated Gate & Hard-Lock Verification

| Check | Result |
|---|---|
| `export_bible.audit_ot_chapter("ISA", ch, src, tr)` (`ch 6–12`) | **`([], [])` on all `7/7` chapters** |
| `verify_major_prophets.py ISA` (`ISA 6–12` scoped) | **`0` non-auditor errors** (`7/7` intentional `missing auditor_model`) |
| `auditor_model` | **`""`** on all `7/7` chapters (preserved for Pass 3) |
| Prose vs. poetry & `\n` parity | **`47` prose vv** (`0` `\n`) + **`90` poetic vv** (exact `\n` parity across `OAV`/`OLV`/`ODV`) |
| Divine Name parity (`H3068`/`H3069`) | `H3068=35` + `H3069=3` (`7:7, 10:23, 10:24`) = **`38` exact parity** across all 3 tiers (`0` all-caps `LORD`) |
| Compound `אֲדֹנָי יְהוִה` (`7:7, 10:23, 10:24`) | **PASS** (`Lord YHWH` / `Lord Yahweh` / `Sovereign Yahweh`) |
| `12:2` `H3050` (`יָהּ`) | **PASS** (`Yah` across all 3 tiers) |
| `7:11` `H7585` (`שְׁאָלָה`) | **PASS** (`Sheol` across all 3 tiers; *qamets* double-entendre note intact) |
| `7:14` `הָעַלְמָה` | **PASS** (`young woman` across all 3 tiers; Swete `παρθένος`, `Matt 1:23`, and `1QIsaᵃ` `וקרא` note intact) |
| Pass 2A fixes preserved | **PASS**: `10:12` `OLV` `the fruit of the arrogant heart` verbatim; `9:10`, `11:15`, `12:2` `1QIsaᵃ` notes untouched |
| *Ketiv/Qere* (`6/6`: `9:2, 9:6, 10:6, 10:13, 10:32, 12:5`) | **PASS** (primary tiers follow *Qere*; all `6/6` notes intact) |
| `8:23–9:20` `[EV ...]` versification tags | **PASS** (`[EV 9:1]` through `[EV 9:21]` verified across all `21` vv) |
| Word ratios (`[0.85, 4.20]`) | **PASS** (observed span **`[1.00, 3.50]`** across `137` vv × `3` tiers) |
| Typography & hygiene | `0` ASCII quotes, chapter-level balanced curly quotes (`“ ”`), `0` `behold`, `0` `shall`/contractions/`[...]` in `OLV`/`ODV`, `0` doubled words, `0` stray `*`/`_`, `0` internal meta-language |

---

## 2. Clean-Room & Poetic-Craft Summary (`77` Surgical `OLV` Edits)

- **Chapters edited:** `ch_06.json` (`13`), `ch_07.json` (`10`), `ch_08.json` (`10`), `ch_09.json` (`11`), `ch_10.json` (`13`), `ch_11.json` (`14`), `ch_12.json` (`6`).
- **`OAV`, `ODV`, and all `exegetical_note` entries left untouched** (already faithful, idiomatic, and clean-room verified).
- **Internal Motif Harmonizations (incl. `ISA 1–5` links):**
  - `2:12–14 ↔ 6:1`: **`lofty and raised high`** aligned for `רָם וְנִשָּׂא`.
  - `5:25 ↔ 9:11, 9:16, 9:20, 10:4 ↔ 12:1`: unified fivefold refrain **`Through all this his anger has not turned back,\nand his hand remains outstretched.`** (replacing verbatim KJV/ESV `For all this... stretched out still`), directly echoed and resolved by **`9:12`** (`did not turn back`) and **`12:1`** (`your anger turned back`).
  - `6:4 ↔ 7:2`: **`shook`** (`נוּעַ`) preserved across temple thresholds and royal heart.
  - `6:7 ↔ 1:4`: **`iniquity`** (`עָוֺן`) restored in `6:7`.
  - `7:6 ↔ 7:16`: **`fill it with dread`** (`קוּץ`) aligned with `in dread`.
  - `9:3 ↔ 10:27`: **`yoke` / `burden` / `shoulder`** preserved.
  - `9:4 ↔ 9:18`: **`fuel for the fire`** (`מַאֲכֹלֶת אֵשׁ`) preserved.
  - `10:26`: capitalized **`Rock of Oreb`** to match `ODV`.
  - `10:30 ↔ 12:6`: **`Cry aloud`** (`צַהֲלִי`) linked across fear and exultation.
  - `11:8`: aligned **`over the viper’s den`** (`עַל`) and **`viper`** (`צִפְעוֹנִי`) with `OAV`/`ODV` and note (replacing ESV `adder`).
  - `11:16`: preserved Hebrew preposition **`from Assyria`** (`מֵאַשּׁוּר`).

---

## 3. Itemized `OLV` Edits Applied

| Ch | Verses Edited | Key Clean-Room / Poetic Changes |
|---|---|---|
| **6** (`13`) | `6:1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13` | De-echoed KJV/ESV/NIV across the entire call vision: `6:1` (*seated on a throne lofty and raised high, and the hems of his robe filled the temple*), `6:2` (*stood in attendance… veiled his face… veiled his feet*), **`6:3`** (*One called to another, saying… the fullness of all the earth is his glory!*), `6:4` (*threshold foundations shook… filled with smoke*), `6:5` (*Woe to me! I am ruined… with unclean lips…*), `6:6` (*glowing ember in his hand, taken with tongs*), `6:7` (*touched it to my mouth… iniquity has departed*), `6:8` (*Lord’s voice asking… Here I am; send me!*), **`6:9–10`** (*Hear relentlessly, yet do not discern; see relentlessly, yet do not know!* / *Make fat the heart of this people, weigh down their ears, and smear shut their eyes*), `6:11–12` (*crash into ruin… ground is ruined into desolation… banishes humanity far away*), `6:13` (*burned bare… a holy seed is its stump*). |
| **7** (`10`) | `7:2, 4, 6, 8, 9, 13, 14, 17, 20, 22` | `7:2` (*settled upon Ephraim… shook like forest trees before a wind*), `7:4` (*Keep guard and stay calm… two smoking stubs of firebrands, over the burning anger*), `7:6` (*fill it with dread*), `7:8–9` (*Ephraim will shatter and be a people no more* / *hold firm in trust, you will not remain firm at all*), `7:13` (*too small a matter… exhaust mortals*), **`7:14`** (*Look, the young woman is pregnant and will bear a son, and she will name him Immanuel* — Hard Lock preserved, KJV `with child` de-echoed), `7:17` (*days unlike any… broke away from Judah—the king of Assyria*), `7:20` (*hired razor from beyond the River*), `7:22` (restored active voice: *for everyone left within the land will eat curds and honey*). |
| **8** (`10`) | `8:1, 2, 3, 8, 9, 10, 11, 14, 21, 23` | `8:1` (*with an ordinary stylus* vs. ESV `common characters`), `8:2` (*faithful witnesses*), `8:3` (*drew near to the prophetess*), `8:8` (*surge into Judah, overflowing and sweeping through*), `8:9–10` (*Break in pieces… Gird yourselves, yet be shattered!* / *Lay a plan, yet it will be undone*), `8:11` (*gripping me with a strong hand*), `8:14` (*a stone of striking and a rock of stumbling… to those who dwell in Jerusalem*), `8:21` (*hard-pressed and hungry… flare up in rage*), **`8:23` `[EV 9:1]`** (*Yet no gloom will lie on her who was in anguish… treated lightly… glorify the Way of the Sea*). |
| **9** (`11`) | `9:1, 2, 3, 4, 5, 6, 9, 11, 12, 16, 20` | De-echoed iconic **`9:1–6` `[EV 9:2–7]`**: `9:1` (*those settled in a land of deep shadow—upon them a light has shone*), `9:2` (*enlarged the nation; magnified its joy… joy of harvest… dividing spoil*), `9:3` (*heavy yoke of burden, the crossbar across their shoulder, the taskmaster’s rod*), `9:4` (*marching boot that tramps in battle’s tumult… cast to the burning*), **`9:5`** (*For a child is born to us, a son is given to us… name will be proclaimed: Wonderful Counselor, Mighty God, Everlasting Father, Prince of Peace*), **`9:6`** (*To the increase of his dominion and of peace… establish and sustain it… from now and forever… bring this to pass*), `9:9` (*mud bricks… hewn stone… felled*), **`9:11, 16, 20`** refrain harmonized with `5:25`, `9:12` (*turn back* pun restored), `9:16` (*shows no compassion… utters folly*). |
| **10** (`13`) | `10:2, 3, 4, 6, 7, 12, 13, 14, 15, 18, 20, 24, 26` | `10:2` (*turning the needy aside… afflicted of my people… taking widows as their spoil and plundering the orphan!*), `10:3` (*storm-ruin arrives from afar… store your wealth*), `10:4` refrain harmonized with `5:25`, `10:6` (*mud in the streets*), `10:7` (*does not see it so… destruction fills his heart—to cut off nations not a few*), **`10:12`** (**`the fruit of the arrogant heart`** preserved verbatim; `on Jerusalem` → `in Jerusalem`; ESV `boastful look` → `vaunting pride of his eyes`), `10:13` (*for I am discerning*), `10:14` (*reached, as into a nest… abandoned eggs… not one fluttered a wing*), `10:15` (*against the one who hews… wave the one who lifts it*), `10:18` (*body and soul alike*), `10:20` (*lean no longer… lean in truth on Yahweh*), `10:24` (*Do not fear Assyria… as Egypt once did*), `10:26` (*Rock of Oreb*). |
| **11** (`14`) | `11:1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 14, 16` | De-echoed iconic **`11:1–9`**: `11:1` (*spring from the stump of Jesse*), `11:2` (tightened opening line), `11:3` (*sight of his eyes… render verdict by the report of his ears*), `11:4` (*judge the poor with righteousness… humble of the earth… put the wicked to death*), `11:5` (*belt around his waist… belt around his loins*), `11:6` (*lodge beside the lamb… lie down with the kid… fatling… with a little child to lead them*), `11:7` (*Cow and bear will graze side by side… lion, like an ox, will eat straw*), `11:8` (*over the cobra’s hole… reach a hand over the viper’s den*), `11:9` (*do no harm and no ruin… filled with the knowledge of Yahweh just as waters cover the sea*), `11:10` (*rallying banner… seek out… resting place will be glory*), `11:11–12` (*once more reach out… gather the exiles… scattered of Judah*), `11:14` (*extend their hand… subject to them*), `11:16` (*still left from Assyria… on the day it came up*). |
| **12** (`6`) | `12:1, 2, 3, 4, 5, 6` | De-echoed entire salvation hymn: `12:1` (*On that day you will say: “I thank you, Yahweh… your anger turned back”* — resolves `5:25/9–10` refrain!), **`12:2`** (*Look, God is my salvation! I will trust and not tremble in dread; for Yah Yahweh is my strength and my song—he has become my salvation”* — `H3050` `Yah` locked!), `12:3` (*draw water in joy from the springs of salvation*), `12:4` (*invoke his name! Declare his deeds… proclaim how exalted is his name!*), `12:5` (*done majestic deeds! Let this be made known across all the earth* — `K/Q` preserved!), `12:6` (*Cry aloud and ring with joy, O inhabitant of Zion*). |

---

## 4. Verdict

**PASS 2B COMPLETE (`77` surgical `OLV` edits, `0` errors, `0` warnings, all Pass 2A fixes and Hard Locks intact, `auditor_model == ""`). Ready for Pass 3.**
