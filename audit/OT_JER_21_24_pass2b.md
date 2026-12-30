# Pass 2B Audit Report — Jeremiah (`JER`) Chapters 21–24

- **Scope:** `json/ot/JER/ch_21.json` – `ch_24.json` (`94` verses: `38` poetry / `56` prose)
- **Focus:** Clean-room de-echoing (vs. KJV, ESV, NIV, NASB, BSB, CSB), poetic cadence & parallelism, tier separation (`OAV`/`OLV`/`ODV`), leitmotif consistency, typography & hygiene sweep
- **Charter:** `CHARTER.md` (v2.0) — `auditor_model: ""` preserved on all 4 chapters
- **Prior Pass 2A Lock:** **10/10** Pass 2A `exegetical_note` edits preserved verbatim (`22:23, 22:30, 23:10, 23:12, 23:14, 23:26, 23:29, 23:36, 23:39, 24:9`)

---

## 1. Quantitative & Hygiene Verification Summary

| Check | Expected / Lock | Verified Post-Edit | Status |
|---|---|---|---|
| Verses (`ch 21 / 22 / 23 / 24`) | `14 / 30 / 40 / 10` (`94`) | `14 / 30 / 40 / 10` (`94`) | PASS |
| Poetry / Prose split | `38` poetry / `56` prose | `3/11, 19/11, 16/24, 0/10` (`38 / 56`) | PASS |
| `\n` line-break parity across 3 tiers | Exact match on all `94` vv | `0` mismatches | PASS |
| Divine Name (`H3068`) | `72 / 72 / 72` (`0` `LORD`) | `OAV YHWH=72, OLV Yahweh=72, ODV Yahweh=72, LORD=0` | PASS |
| `נְאֻם־יְהוָה` (`H5002`) | `22 / 22 / 22` locked | `22 / 22 / 22` (`0` variants) | PASS |
| `יְהוָה צְבָאוֹת` (`H6635`) | `3 / 3 / 3` (`hosts`/`hosts`/`armies`) | `3 / 3 / 3` (`23:15, 23:16, 23:36`) | PASS |
| `נְבוּכַדְרֶאצַּר` (`H5019`) | `4` (`Nebuchadrezzar` / `Nebuchadnezzar`) | `4 / 4 / 4` (`21:2, 21:7, 22:25, 24:1`) | PASS |
| `מַשָּׂא` (`H4853`) pun (`23:33–38`) | `8` (`burden [oracle]` / `burden` / `burden`) | `8 / 8 / 8` (`23:33[2], 34[1], 36[2], 38[3]`) | PASS |
| `23:5–6` Branch & Throne Name Lock | `righteous Branch`; `YHWH`/`Yahweh Is Our Righteousness` | Intact across all 3 tiers | PASS |
| `Pass 2A` `exegetical_note` edits | `10 / 10` verbatim intact | `10 / 10` verbatim intact | PASS |
| Quotes, brackets, archaicisms, contractions | `0` ASCII, balanced curly (incl. cross-verse), `0` `[...]` / archaic / contractions in `OLV`/`ODV` | `0` violations | PASS |
| Doubled words, stray chars, meta-language | `0` | `0` violations | PASS |
| Greek NFC / bare OXIA / stray `.` after `;`/`·` | `0` | `0` violations (`0` bare OXIA; NFC clean) | PASS |
| `auditor_model` | `""` on all 4 chapters | `""` on `ch 21–24` | PASS |

---

## 2. Highlighted Famous Jeremiah Lines De-Echoed

| Ref | Prior Echo / Issue | Revised Clean-Room Rendering |
|---|---|---|
| **`21:8`** | *way of life and the way of death* (verbatim KJV/ESV/NIV/NASB/CSB) | `OLV`: *“I lay before you the road of life and the road of death.”* / `ODV`: *“I am offering you the path to life and the path to death.”* |
| **`22:13`** | *builds his house by unrighteousness* (ESV/NASB/CSB; also missed MT `בְּלֹא`) | `OLV`: *“raises his house without righteousness / and his upper rooms without justice, / who drives his fellow to work unpaid”* / `ODV`: *“builds his palace apart from righteousness / and adds its upper stories without justice”* |
| **`22:29`** | *O land, land, land, hear the word of Yahweh!* (ESV echo) | `OLV`: *“Land, land, land— / hear Yahweh’s word!”* / `ODV`: *“Land, land, land, / listen to Yahweh’s message!”* |
| **`23:5–6`** | Verbatim ESV royal-oracle cadence surrounding locked title | `OLV`: *“Look, days are coming—declares Yahweh—when I will raise up for David a righteous Branch. He will reign as king and govern wisely, practicing justice and righteousness in the land.”* / v. 6: *“In his days Judah will be delivered, and Israel will live in safety; and this is the name people will call him: ‘Yahweh Is Our Righteousness.’”* (ODV also refreshed; **`Yahweh Is Our Righteousness`** lock intact!) |
| **`23:23`** | *Am I a God at hand… and not a God far away?* (verbatim ESV) | `OLV`: *“Am I a God close by—declares Yahweh— / and not a God far off?”* (preserves MT interrogative `הַאֱלֹהֵי`) |
| **`23:29`** | *Is not my word like fire* + *hammer that shatters rock* | `OLV`: *“Is my word not like fire—declares Yahweh—like a hammer shattering rock?”* (`ODV` keeps *sledgehammer that shatters solid rock*) |
| **`24:7`** | *I will give them a heart to know that I am…* (verbatim ESV/NIV/NASB/CSB) | `OLV`: *“I will grant them a heart capable of knowing me—that I am Yahweh. They will belong to me as my people, and I will be their God, for with their whole heart they will return to me.”* / `ODV`: *“I will give them a heart that truly knows me as Yahweh. They will be my people, and I myself will be their God, because they will turn back to me wholeheartedly.”* |

---

## 3. Complete Itemized Edit Log (`72` Verses Modified — Main Text Only)

*Zero `exegetical_note` fields modified; zero `OAV` fields modified (hyper-literal study alignment preserved).*

- **`ch_21.json` (`10` vv):**
  - `21:2` (`OLV`, `ODV`): De-echoed *making war / deal with us according to all his wondrous deeds* → *waging war / act for us in keeping with all his wonders*; tightened `ODV` to *with all his mighty wonders* (exact `כָּל־`).
  - `21:4` (`OLV`): *weapons of war* → *weapons of battle*; *beyond the wall … into the heart of this city*.
  - `21:5` (`OLV`, `ODV`): Broke 18-word ESV/NASB Exodus-reversal echo → *with a hand stretched out and a mighty arm, in anger, fury, and great wrath* (`ODV`: *a powerful arm, in blazing anger, fury, and overwhelming wrath*).
  - `21:7` (`OLV`): Tightened triad (*pestilence, sword, and famine*), preserved triple *into the hand of*, de-echoed closing mercy negation → *at the sword’s edge; he will show them no pity, neither spare them nor feel compassion.*
  - `21:8` (`OLV`, `ODV`): De-echoed famous *way of life and the way of death* → *road* (`OLV`) / *path* (`ODV`).
  - `21:9` (`OLV`): Tightened *by sword, famine, and pestilence*.
  - `21:10` (`OLV`, `ODV`): De-echoed *set my face against this city for harm and not for good* → *turned my face … toward ruin and not toward good … burn it in flames* (`ODV`: *turned against this city to bring disaster, not good*).
  - `21:12` (`OLV`, `ODV`): Refined poetic cadence & de-echoed (*Render justice morning by morning / and rescue the despoiled from the oppressor’s hand, / lest my fury flare out like fire and burn beyond all quenching, / because of the evil of your doings*); `ODV` singular *oppressor’s grip*.
  - `21:13` (`OLV`, `ODV`): *O enthroned above the valley, / O crag of the flatland … Who can descend upon us? / Who can enter our lairs?* (matches `מְעוֹנוֹתֵינוּ` imagery); `ODV`: *invade our fortified dens*.
  - `21:14` (`OLV`): *call you to account for the fruit of your doings … spark a flame within her forest, / and it will consume everything encircling her.*

- **`ch_22.json` (`23` vv):**
  - `22:3` (`OLV`): Aligned to `OAV`/MT (*sojourner, the orphan, or the widow*), broke ESV *resident alien, the fatherless, and the widow* & *shed innocent blood* → *spill no innocent blood*.
  - `22:4` (`OLV`): *riding in chariots and on horses* → *drawn in chariots and mounted on horses*.
  - `22:6` (`OLV`): Restored direct MT metaphor (dropped unattested *like*): *You are Gilead to me, / the lofty crest of Lebanon; / yet I swear I will reduce you to a wilderness, / to cities without inhabitant.*
  - `22:7` (`OLV`): *hew down your choicest cedars* → *fell the choicest of your cedars*.
  - `22:9` (`OLV`): Broke 11-word ESV/NASB echo → *And they will reply, ‘Because they forsook the covenant of Yahweh their God, bowed in homage to other gods, and served them.’*
  - `22:10` (`OLV`): De-echoed & sharpened `תָּנֻדוּ` imagery → *Shed no tears for the dead, / nor nod in sorrow over him; / weep aloud and bitterly for the one who departs, / for he will not return again / or look upon the soil of his birth.*
  - `22:12` (`OLV`): Broke ESV/KJV *carried him captive, there he will die* → *where they have exiled him, there he will die; / this land he will never look on again.*
  - `22:13` (`OLV`, `ODV`): De-echoed & restored exact MT `בְּלֹא` (*without righteousness … without justice*).
  - `22:14` (`OLV`): *a vast house / with broad upper chambers, / carving out wide windows for it, / paneling it in cedar and tinting it vermilion!*
  - `22:15` (`OLV`): De-echoed ESV question cadence → *Are you truly a king because you rival others in cedar? / Did your father not eat and drink / while upholding justice and righteousness?*
  - `22:16` (`OLV`, `ODV`): Broke verbatim NIV *Is that not what it means to know me?* → `OLV`: *Is that not the true knowing of me?*; `ODV`: *Is that not the real meaning of knowing me?*
  - `22:17` (`OLV`): *unjust profit … spilling innocent blood … oppression and crushing violence* (exact `מְרֻצָה II` sense).
  - `22:19` (`OLV`): Front-loaded poetic beat → *A donkey’s burial will be his— / hauled away and flung out / past the gates of Jerusalem.*
  - `22:20` (`OLV`): Broke 17-word ESV/NASB echo → *Ascend Lebanon and wail, / lift your voice across Bashan, / and cry aloud from Abarim, / for every lover of yours lies shattered.*
  - `22:21` (`OLV`): Broke verbatim ESV & restored plural `שַׁלְוֺתַיִךְ` → *when you lived at ease*.
  - `22:22` (`OLV`): Preserved `רָעָה` pun (*The wind itself will shepherd all your shepherds*) while breaking ESV cadence.
  - `22:23` (`OLV`): Broke ESV *nested in the cedars… pain as of a woman in labor* → *O dweller high in Lebanon, / nested among the cedars, / how loudly you will groan when pangs overtake you, / writhing like one in labor!*
  - `22:24` (`OLV`): *yet from there I would tear you off* → *still I would wrench you off from there.*
  - `22:26` (`OLV`): Broke 22-word ESV echo while retaining **`טוּל`** root link (*fling*) to v. 28 (*flung*).
  - `22:27` (`OLV`): *to which their souls ache to return, back there they will never return* (`שׁוּב` motif intact).
  - `22:28` (`OLV`): Broke 25-word ESV echo → *scorned, broken jar, / a vessel in which no one takes pleasure … lineage flung away, / cast off into a land unknown to them?*
  - `22:29` (`OLV`, `ODV`): *Land, land, land— / hear Yahweh’s word!* / *Land, land, land, / listen to Yahweh’s message!*
  - `22:30` (`OLV`): Tightened lineation → *for none of his line will prosper / to take David’s throne / or rule in Judah ever again.*

- **`ch_23.json` (`32` vv):**
  - `23:1` (`OLV`): *destroy … sheep* → *ruin and scatter the flock of my pasture* (breaks 13-word ESV/NASB echo & matches MT `צֹאן`).
  - `23:2` (`OLV`): Preserved `פָּקַד` pun + emphatic *You yourselves*, broke ESV echo.
  - `23:3` (`OLV`): Broke ~30-word ESV echo while keeping canonical Gen 1:28 allusion *be fruitful and multiply* & `שׁוּב` (*return them*).
  - `23:4` (`OLV`): Broke verbatim ESV echo → *raise up shepherds … tremble or be dismayed, and not one will be missing.*
  - `23:5` (`OLV`, `ODV`): De-echoed surrounding ESV wording; preserved `a righteous Branch` and `justice and righteousness`.
  - `23:6` (`OLV`, `ODV`): De-echoed surrounding ESV wording (`delivered … live in safety … people will call him`); **`YHWH`/`Yahweh Is Our Righteousness` lock 100% preserved**.
  - `23:7`–`23:8` (`OLV`): De-echoed New Exodus oath phrasing; preserved `land` / `soil` distinction.
  - `23:9` (`OLV`): Broke 24-word ESV echo with taut poetic rhythm (*My heart lies broken inside me; / every bone of mine quivers … like a mighty man mastered by wine*).
  - `23:10` (`OLV`): Broke verbatim ESV echo → *teems with adulterers … grazing grounds of the desert are parched … their strength is not upright.*
  - `23:11` (`OLV`): Restored `חָנֵף` link (*profane*) & broke ESV echo.
  - `23:12` (`OLV`): *their path will turn slippery beneath them; / into thick gloom they will be shoved and fall … calamity … year of their reckoning.*
  - `23:13` (`OLV`): Broke ESV echo → *Among Samaria’s prophets I saw something unseemly … in Baal’s name / and caused my people Israel to stray.*
  - `23:14` (`OLV`): Broke ESV echo → *a thing appalling: / adultery and walking in falsehood; / they brace the hands … none turns back … To me they are all like Sodom, / and her residents like Gomorrah.*
  - `23:15` (`OLV`): Linked `חֲנֻפָּה` (*defilement*) to v. 11 (*profane*); kept `Yahweh of hosts`.
  - `23:16` (`OLV`): Rendered `מַהְבִּלִים` as *empty vapor* & broke ESV echo.
  - `23:17` (`OLV`): *Again and again they tell those who spurn me … All will be peace for you! … marching in a stubborn heart … No calamity will overtake you.*
  - `23:18` (`OLV`): Broke ESV *stood in the council of the LORD* echo → *Yahweh’s council … given ear to his word and heeded it?*
  - `23:19` (`OLV`): *Yahweh’s storm—his fury has broken loose, / a tempest whirling on itself; / it will spin down upon the wicked’s head* (exact singular `רֹאשׁ`).
  - `23:20` (`OLV`): Broke ESV/NIV echo while preserving *turn back* (`שׁוּב`).
  - `23:21` (`OLV`): Broke 19-word ESV/NIV/NASB/CSB echo with four-beat punch (*I did not send these prophets, / yet still they ran; / I uttered nothing to them, / yet still they prophesied.*).
  - `23:22` (`OLV`): Broke ESV echo while keeping *turning them back* (`שׁוּב`).
  - `23:23` (`OLV`): Broke verbatim ESV *God at hand … far away* → *Am I a God close by—declares Yahweh— / and not a God far off?*
  - `23:24` (`OLV`): Broke 24-word ESV echo; restored plural *the heavens and the earth*.
  - `23:26` (`OLV`): Aligned `לִבָּם` (*heart’s deceit*) & de-echoed.
  - `23:28` (`OLV`): Broke ESV echo & aligned `בָּר` (*grain*) → *What place has straw beside grain?—declares Yahweh.*
  - `23:29` (`OLV`): *Is my word not like fire—declares Yahweh—like a hammer shattering rock?*
  - `23:30` (`OLV`): Restored MT *each from his neighbor*.
  - `23:31` (`OLV`): *who take up their own tongues and pronounce, “He declares!”* (closer to `הַלֹּקְחִים`, differentiated from `ODV` *wag*).
  - `23:32` (`OLV`): Broke verbatim ESV *lying dreams … recklessness … profit this people at all*.
  - `23:36` (`OLV`): Kept `burden` pun + `Yahweh of hosts`; *Speak no more of … distorted the words* (differentiated from `ODV` *twisted*).
  - `23:40` (`OLV`): Broke verbatim ESV *everlasting reproach and perpetual shame* → *unending reproach and lasting disgrace that will never be forgotten.*

- **`ch_24.json` (`7` vv):**
  - `24:1` (`OLV`): Tightened directly to MT (*Yahweh showed me two baskets of figs set before the temple of Yahweh—this was after…*).
  - `24:5` (`OLV`): Restored explicit `לְטוֹבָה` (*for good*) & broke ESV echo (*dispatched from this place to the Chaldeans’ land*).
  - `24:6` (`OLV`): Broke 30-word ESV echo; restored singular `עֵינִי` (*my eye*); kept all four `1:10` commission verbs (*build, tear down, plant, uproot*).
  - `24:7` (`OLV`, `ODV`): Broke iconic ESV/NIV/NASB/CSB echo while preserving covenant formula, *heart*, *knowing me*, and `שׁוּב` (*return* / *turn back*).
  - `24:8` (`OLV`): *those who dwell* → *those settled in the land of Egypt*.
  - `24:9` (`OLV`): Broke ESV echo across the 6 curse nouns (*a terror and a ruin to every kingdom of the earth—an object of scorn and a proverb, a mocking taunt and a curse—wherever I drive them*).
  - `24:10` (`OLV`): Aligned `הָאֲדָמָה` (*ground*) & differentiated from `ODV` (*swept completely off the ground*).

---

## 4. Post-Edit Verification Output

- **`export_bible.audit_ot_chapter("JER", ch, src, tr)`:**
  - `Ch 21: errors=0, warnings=0 | vv=14 poet=3 prose=11 auditor_model=''`
  - `Ch 22: errors=0, warnings=0 | vv=30 poet=19 prose=11 auditor_model=''`
  - `Ch 23: errors=0, warnings=0 | vv=40 poet=16 prose=24 auditor_model=''`
  - `Ch 24: errors=0, warnings=0 | vv=10 poet=0 prose=10 auditor_model=''`
- **`verify_major_prophets.py JER` (filtered to `ch 21..24`):**
  - Only the 4 expected notices: `[ERR] JER 21–24: missing auditor_model` (`auditor_model: ""` intentionally preserved for Pass 3). Zero other errors or warnings in ch. 21–24.
- **Ready for Pass 3** (final adversarial verification & `auditor_model` stamping).
