# Running *The Inquisition* with V20 and V20 Dark Ages

*The Inquisition* (White Wolf, 1995) is a classic **Second Edition** book. Its
rules are written for *Vampire: The Masquerade* Second Edition. It also borrows
from books this library doesn't hold:
- *The Vampire Players Guide*: Merits & Flaws, Secondary Abilities and weapon
  stats.
- *Hunters Hunted* (1992): mortal hunters.
- *Ascension's Right Hand* and *The Book of Madness*: hedge magic, spirits and
  demons.
- *Halls of the Arcanum* and *Wraith: The Oblivion*.

It is also a **modern-nights** book, set in 1995. Converting it is therefore
two different jobs, depending on where the chronicle is set:

- **A V20 modern-nights chronicle.** Much of the work is already done. *The
  Hunters Hunted II* (`v20-hunters-hunted-ii`, 2013), V20's own hunter book,
  reprints and updates this book's Society of Leopold material. That covers
  the sub-orders, the sects, the Mob and Status Backgrounds, half the Merits &
  Flaws, Theurgy and the named relics (HH2 pp. 118-127, 158-159). For most
  subsystems the question is "HH2's version or this book's?" The rest of the
  job is bringing in what HH2 dropped. *The Inquisition* is the bigger book on
  faith, holy ground, torture and chapter houses.
- **A V20 Dark Ages chronicle.** The Society has to be moved back in time.
  This book's own history says which parts of it exist in which century. V20
  Dark Ages' own True Faith, Road and Ability list then replace this book's.

The sections below set out what already lines up, then what conflicts, then a
house-rule package for each target, and last, lore hooks. Like
`dark-ages-inquisitor/dark-ages-inquisitor-v20-conversion.md`, this is a fan
conversion, not an official one. Treat it as a starting point to playtest.

## Page numbers in this document

Every page cited here is a **database page**, the number that
`query_chunks.py --page N` returns in each bundle. These differ from the
printed page numbers:

| Short name | Bundle | Database page = printed page + |
|---|---|---|
| TI | `the-inquisition-2nd-edition` | 2 |
| HH2 | `v20-hunters-hunted-ii` | 1 |
| V20 | `v20-core` | 8 |
| V20 DA | `v20-dark-ages` | 1 |
| DA:I | `dark-ages-inquisitor` | 2 |

Cross-references *inside* the books use printed numbers. For example, HH2's
"see V20, p. 280" is printed page 280, which is V20 database page 288.

## The good news: what already lines up

- **Core engine.** The basics carry over unchanged:
  - d10 pools at difficulty 6.
  - The same three Virtues.
  - Willpower = Courage.
  - Mortal Humanity = Conscience + Self-Control.
  - The seven-level health track.
- **Mortal character creation matches V20 as printed.** This book's budget
  (TI pp. 52-54) is identical to V20's own ghoul rules (V20 p. 505):
  - Attributes 6/4/3 and Abilities 11/7/4.
  - 5 Background dots and 7 Virtue dots.
  - 21 freebie points: Attribute 5 per dot, Ability 2, Background 1,
    Willpower 1.

  This book never prices Virtues or Humanity, though it says Humanity can be
  raised with freebies (TI p. 54). Use V20's ghoul costs: Virtue 2 per dot,
  Humanity 1 per dot. *Hunters Hunted II* is more generous on Abilities and
  stricter on Humanity: Abilities 13/9/5 (optionally Attributes 7/5/3), and
  Humanity 2 per dot (HH2 p. 36). This is the same split
  `dark-ages-inquisitor`'s conversion document found.
- **Numina already cost the same.** This book charges 7 freebies per dot
  for Theurgy and True Faith, and raises Theurgy at current rating ×7 XP (TI
  pp. 54, 63, 66). HH2 charges 7 freebies per dot for every Numina Path, and
  current rating ×7 XP to raise it (HH2 pp. 36, 71). V20's True Faith Merit is
  7 points (V20 p. 502).
- **The Society itself carried forward.** HH2 reuses this book's Society
  material, often word for word (see `book_index.md`'s edition note). Status
  keeps the same five ranks (Tertiary, Councillor, Abbé, Censor, Provincial).
  Mob keeps the same head-counts: 2, 4, 7, 15 and 25 people (TI pp. 58-59;
  HH2 pp. 123-124). Ten of this book's Merits & Flaws reappear in HH2 at the
  same cost, and an eleventh at a different one.
- **Interrogation exists natively.** V20 and V20 Dark Ages share a violent
  interrogation system (V20 p. 274; V20 DA p. 339). It does the job this
  book's torture system does, so the two can be merged (see conflict 7).

## Where they actually conflict

### 1. True Faith: four different systems, and this book's is the biggest

This book rates True Faith **1 to 10** and gives it a full rules set:
- Blessings and blessed items.
- Faith healing and holy days.
- Pooled Faith between believers.
- Countermagick against mages.
- A rank of "Beatific" saints at Faith 6+.
- A graded menu of miracles at Faith 6-10 (TI pp. 65-72).

The V20 books stop player characters at 5 and leave miracles to the story:

| | *The Inquisition* (TI pp. 54, 65-72) | V20 core (V20 pp. 380-381, 502) | *Hunters Hunted II* (HH2 pp. 71, 84-86) | V20 Dark Ages (V20 DA pp. 393-396) |
|---|---|---|---|---|
| Scale | 1-10 | 1-5. Above 5 only for saints, "one in a billion… unlikely to enter a chronicle" | 1-5 (one Numina Path) | 1-5. Holy Artifacts can raise the *effective* rating to 10 |
| Cost / start | 7 freebies per dot. No starting cap for mortals; supernaturals max 1. XP: current ×3 up to 5, then ×5 | True Faith Merit (7 pts) grants 1 dot. Rises or falls at the Storyteller's discretion | 7 freebies per dot, max 1 at start. Later dots only when the Storyteller says so | Free: player's choice with Storyteller approval. Max 1 at start. Growth is story-driven |
| Prerequisite | Humanity 9. All Faith lost below 9 | Humanity 9. All Faith lost if a single Humanity point is lost | "High Humanity" (no number) | Lost if Road falls below 7. Earned back from 1 |
| Everyday effect | Adds to Willpower and Virtue rolls. Can stand in for Willpower when Willpower runs out | Adds a die per dot to Willpower and Virtue rolls | +1 Willpower per dot. Faith dice subtract successes from powers used on the character | +1 Willpower per dot. Subtract Faith from successes of powers used on the character |
| Repelling vampires | Faith vs. the vampire's Willpower. Successes = steps back. 5 successes = flight or one non-aggravated health level | Faith vs. current Willpower points. Successes = steps back | Spend Willpower. Faith vs. permanent Willpower. Successes = turns of flight | Spend Willpower. Faith vs. current Willpower points. Successes = turns of flight |
| Holy symbol touching a vampire | **Non-aggravated** damage per success (aggravated at 5 successes is optional) | Aggravated per success | Aggravated per success | Aggravated per success |
| Mental protection | Not by level. Beatific (6+) see through Obfuscate | •• resist Dominate. •••• immune to Dominate, Presence and Obfuscate, and can't be ghouled | ••• immune to mind powers. •••• immune to Presence; can't be ghouled | ••• immune to mind powers. •••• immune to Presence and the Blood Oath; can't be ghouled |
| Miracles | Faith 6-10, with a menu up to cleansing the Embrace or granting Golconda at Faith 10 (TI p. 72) | Up to the Storyteller | No system; at most once per story | No system; at most once per story |

The real problems:
- **The 6-10 band.** It has no V20 counterpart. V20 core comes closest by
  allowing ratings above 5 for saints (V20 p. 381).
- **The default damage.** This book makes a holy symbol's touch
  *non-aggravated* by default. It says outright that this departs from
  *Hunters Hunted*'s rule (TI p. 68).
- **The prerequisite.** V20 core and this book share Humanity 9. V20 Dark
  Ages uses Road 7, and HH2 sets no number.
- **The Willpower link.** This book lets Faith *replace* spent Willpower.
  HH2 and V20 Dark Ages instead *add* a Willpower dot per Faith dot. Use one
  approach or the other, not both.
- **A slip in this book.** TI p. 66 says lost Faith comes back when Humanity
  returns "to ten." The threshold everywhere else is 9.

Nothing in V20 replaces the smaller tools, so they can come across as they
are: blessings, blessed items, faith healing, holy days, pooling,
countermagick against mages, and Faith against wraith possession (TI pp.
66-70).

### 2. Theurgy: HH2 folded it into its own Paths, and Via Ignis doesn't fit

This book's Theurgy "is simply hedge magic" in Christian dress (TI p. 63).
It has five Ways, priced at 7 freebies per dot. Each dot includes one Ritual,
and extra Rituals cost 3 freebies or the Way's level ×3 XP (TI p. 63). HH2
(pp. 126-127) handles it differently:

- **Via Medicamenti, Via Oraculi and Via Ignis** are, in HH2's words, just
  the Society's names for HH2's **Path of Healing**, **Path of Divination**
  and **Pyrokinesis**. The first two are fair matches.
  - Via Ignis loses its character. In this book it is a Willpower-fuelled
    holy fire. It is lit in the hand or wrapped around a melee weapon, rolled
    as Dexterity + Brawl or Athletics, and can deal aggravated damage (TI pp.
    63-64).
  - HH2's Pyrokinesis is a *Psychic Phenomena* Path. HH2 says a mortal
    "rarely" has more than one class of Numina (HH2 p. 71). So mapping Via
    Ignis onto it quietly makes a Theurgist half-psychic.
- **Via Geniorum** is rebuilt.
  - *This book:* grades by the **power of the spirit**: Calling, then Spirit,
    Minor, Prime and Great Summoning. Each grade has its own Summoning,
    Binding, Dismissal and Protection rituals. It refers to *The Book of
    Madness* for demons (TI pp. 64-65).
  - *HH2:* grades by **what the Theurgist can do**: Revelation, then
    Protection, Dismissal, Summoning and Binding. It adds a true-names system
    (HH2 pp. 126-127).
- **Via Necromantiae** changes shape too.
  - *This book:* three ungraded rites (Communication, Warding and Expulsion).
    Expulsion is Manipulation + Occult with a maximum difficulty of 10 (TI p.
    65).
  - *HH2:* five graded rites, adding Wakening (questioning a fresh corpse)
    and Vivification (animating one). Expulsion becomes Charisma + Occult
    with a maximum difficulty of 9 (HH2 p. 127).
- **Restrictions.** This book's **Weak Willed** Flaw bars Theurgy entirely
  (TI p. 60). HH2 has no such rule.
- **Theurgy in the Society's politics.** This book has the Office of the
  Censor ask Theurgists to "register" (TI p. 45). HH2 makes registration
  mandatory under Bauer and adds a **Sanctioned Witch** Merit (2 pts) for the
  licensed "Judas Witches" (HH2 pp. 123-124).
- **V20 Dark Ages** has no hedge-magic rules for mortals at all.

### 3. Abilities: a 1995 list plus Secondary Abilities

This book uses the Second Edition Ability list and adds seven "Secondary
Abilities" of its own (TI pp. 56-58). Its NPC stereotypes (TI pp. 80-83) also
use *Vampire Players Guide* secondaries: Diplomacy, Interrogation, Debate,
Research, Torture, First Aid, Police Procedure, Electronics, Military Science,
Psychology. Via Medicamenti's roll uses another, Intuition (TI p. 63).

V20 core has a home for leftovers: optional **Hobby Talents**, **Professional
Skills** and **Expert Knowledges** (V20 pp. 111, 115, 118). It even suggests
Diplomacy, Torture, Military Science and Psychology by name. V20 Dark Ages has
no such category, so everything has to fold into its 30 standard Abilities
(sheet, V20 DA p. 485).

| *The Inquisition* | V20 (modern) | V20 Dark Ages |
|---|---|---|
| Acting | Performance (or Subterfuge for lying) | Performance / Subterfuge |
| Dodge | Removed; dodging uses Athletics, so move the dots there | Same |
| Music | Performance | Performance |
| Repair | Crafts | Crafts |
| Security | Larceny | Legerdemain |
| Drive | Drive | Ride |
| Firearms | Firearms | Archery (bows, crossbows). No gunpowder weapon is statted anywhere in this library |
| Bureaucracy | Politics or Finance | Seneschal |
| Finance | Finance | Commerce (a Skill) |
| Computer | Computer | — |
| Science | Science | Academics (natural philosophy) |
| Linguistics | Language Merit (1 pt each, V20 p. 492) | Lingua Franca, Multi-Lingual, Literacy Merits (V20 DA p. 423). Literacy covers Latin |
| Streetwise | Streetwise | No equivalent; Legerdemain or Subterfuge by use |
| **Homiletics** (new Talent) | Expression (or Leadership for rallying a crowd) | Expression |
| **Church History** | Academics (Church history) | Theology or Academics |
| **Church Lore** | Politics (the Church) | Theology or Politics |
| **Inquisition Lore** | Expert Knowledge | Theology or Politics specialty, or keep as a custom Knowledge |
| **Rites** | Academics (Theology) or Occult | Theology |
| **Scripture** | Academics (Theology) | Theology |
| **Supernatural Lore** (bought per creature type, max 1 dot at creation) | Occult with a specialty per creature type | Occult (Enigmas for riddles and codes) |
| Diplomacy / Debate | Hobby Talent / Expression | Etiquette / Expression |
| Interrogation | Use V20's interrogation roll (Manipulation + Empathy or Intimidation) | Same (V20 DA p. 339) |
| Torture | Professional Skill (suggested by V20 p. 115) | Intimidation, or a house Skill |
| Research | V20's Research roll (Intelligence + Academics, Occult or Science, V20 p. 273) | Academics / Investigation |
| First Aid / Police Procedure / Electronics | Medicine / Investigation or Law / Technology | Medicine / Investigation or Law / — |
| Military Science, Psychology | Expert Knowledges (V20 p. 118) | Politics or Leadership / Empathy |
| Intuition | Empathy | Empathy |

Two of this book's Abilities have mechanical hooks worth keeping under
whatever new name they get:
- **Rites** can replace the Occult 3 needed to ward against wraiths, and adds
  to an exorcist's Faith roll (TI p. 68).
- An Intelligence + Rites prayer can serve as a holy symbol (TI p. 69).

V20 Dark Ages' **Theology** absorbs four of this book's six new Knowledges,
which suits a clerical order.

**Awareness** works differently in each book:
- **V20 core:** a mortal needs True Faith 3 before they can buy it (V20 p.
  380).
- **HH2:** sells access through the **Sense Influence** Merit (HH2 p. 152).
- **V20 Dark Ages:** an ordinary Talent.
- **This book:** has no Awareness. Its **Sorcerous Awareness** Merit (4 pts)
  does the job instead (TI p. 60).

### 4. Backgrounds: mostly in HH2, with one quiet swap and one gap

- **Status** and **Mob**: identical ladders in both books. HH2 adds a
  mechanic: the difference in Status is a Social bonus over lower-ranked
  Inquisitors (HH2 p. 124).
- **Relic → Reliquary.** HH2 renames it, lets dots be split across several
  relics or pooled, and burns the dots if the relic is lost (HH2 pp. 123-124,
  158). It also **swaps the top two tiers**:
  - *This book:* •••• "a much-sought relic mentioned in many legends,"
    ••••• "a relic of incredible power" (TI p. 59).
  - *HH2:* •••• "incredible power," ••••• "mentioned in many legends."
- **Cenaculum** has no HH2 counterpart. The nearest is HH2's generic **Base
  of Operations**, which splits its dots among Luxury, Size and Security (HH2
  p. 39). This book's version is tied to the Society:
  - All members take the same rating.
  - The local Provincial must approve it.
  - Each level sets a Faith rating for the building (0 to 3), a monthly
    stipend ($0 to $2,000 in 1995 dollars), retainers, security, technology
    and transport (TI pp. 58, 110-112).
- **Retainers** for Inquisitors are built on 10 freebies, and Society-funded
  ones need Councillor rank. The Society pays at most Resources • (TI p. 59).
  Neither rule is in HH2.
- **V20 Dark Ages** lacks Mob, Relic/Reliquary, Status-in-the-Society and
  Cenaculum, so all four have to be imported. `dark-ages-inquisitor`'s
  **Chapter-House** Background (DA:I p. 157) is the classic Dark Ages
  equivalent of a Cenaculum.

### 5. Merits & Flaws: three direct collisions, one item priced three ways, several orphans

This book prints 26 Merits & Flaws (TI pp. 59-62). It also raises the cap on
Supernatural Flaws from "one or two" to "three or four" for Inquisitors. V20's
ghoul rules and HH2 instead cap Flaws at 7 points (V20 p. 505; HH2 p. 42).

Each entry was checked by exact-name search against V20 core's catalog (V20
pp. 487-503), HH2, and V20 Dark Ages' catalog (V20 DA pp. 419-431).

**Same name, different rules: resolve before play.**
- **Iron Will.**
  - *This book:* 4 pts; a mortal is *immune* to Dominate (TI p. 60).
  - *V20:* 3 pts; mind-altering powers are only at **+3 difficulty**, and
    elder levels can still break through (V20 p. 493).
  - *V20 Dark Ages:* no Iron Will.
  - Note: HH2's Crusader's Sword grants the V20 version.
- **Natural Leader.**
  - *This book:* 1 pt; **−3 difficulty** on leadership situations (TI p. 60).
  - *V20:* 1 pt; **+2 dice** to Leadership, and requires Charisma 3+ (V20 pp.
    495-496).
- **Light Sleeper.**
  - *This book:* a 1-pt Merit for a mortal who needs only four hours' sleep
    (TI p. 62).
  - *V20 and V20 Dark Ages:* a 2-pt Merit for waking *instantly* at any
    disturbance (V20 p. 493; V20 DA p. 423). V20's version also lets a
    vampire ignore its daytime dice limits.
  - Same name, different effect.

**One Merit, three prices.** **Clear Sighted** sees through Obfuscate,
Chimerstry and similar powers on Perception + Alertness, at difficulty power
level + 3. HH2 prints it twice, so between the two books it has three
prices:
- *This book:* 6 pts (TI p. 61).
- *HH2 Chapter Two:* 3 pts as "Clear-Sighted" (HH2 p. 45).
- *HH2 Arcanum section:* 5 pts (HH2 p. 142).

**Carried into HH2: use HH2's text in a V20 game.** HH2 changes only three of
these:
- **Unchanged:** Isolated Upbringing (1), Religious Hysteria (3), Ecstatic
  (2), Fist of God (7), Rebel (1-3), Innocent (1), Aging (3).
- **Ecclesial Rank (1-3):** HH2 defines the tiers as priest, bishop,
  archbishop.
- **Holy Aura (2):** HH2 adds −1 difficulty on all Social rolls. This book
  gives it no dice effect.
- **Ecumenist (4):** in HH2 only *one* participant needs the Merit for
  mixed-faith pooling. This book requires all of them to have it.

Where these sit in HH2: pp. 124-126 (Society section), and pp. 142-143 for
Innocent and Aging (Arcanum section).

**Near-equivalents in V20 core or V20 Dark Ages.**

| *The Inquisition* | Nearest V20 / V20 DA trait | Difference |
|---|---|---|
| Soothing Voice (3; +2 dice on voice rolls) | V20 **Enchanting Voice** (2; −2 difficulty, V20 p. 488) | Dice vs. difficulty |
| Prophetic Ability (4; unbidden visions) | **Oracular Ability** (3) in V20 (p. 501) and V20 DA (p. 427) | Oracular reads omens; Prophetic sends visions |
| Innocent (1) | V20 **Sanctity** (2, V20 p. 496) | Similar "halo effect" |
| Supernatural Enemy (1-5) | **Enemy** (1-5) in V20 (p. 498) and V20 DA | Generic enemy, not specifically supernatural |
| Offensive to Animals (1) | V20 DA **Repulsive to Animals** (2, V20 DA p. 428) | V20 core has only the opposite, Inoffensive to Animals |
| Secret Friendship (2) | V20 **Sleeping With the Enemy** (3, V20 p. 500) | The same idea from the vampire's side |
| Sorcerous Awareness (4) | Awareness (see conflict 3); HH2 **Sense Influence** (3) | — |
| Weak Willed (3) | V20 **Weak-Willed** (3, V20 p. 494) | Compatible. Keep this book's "no Theurgy" clause as an add-on |
| Symbol Independence (3) | — | Largely redundant: V20, HH2 and V20 DA all let prayer serve in place of a symbol, and V20 DA even allows presence alone |

**No equivalent anywhere: import as printed.**
- Anachronism (1): a VPG mortal-society Flaw, and meaningless in a Dark Ages
  game.
- Fountain of Life (5): heals faster, but vampires find the blood twice as
  potent. HH2's Poisonous Blood is its mirror image.
- Dark Heritage (2).
- Disreputable Cenacle (2).

HH2 also adds two Society traits this book lacks: **Sanctioned Witch** (2)
and **Paradise Lost** (2, a lost-Faith Flaw) (HH2 pp. 124, 126).

### 6. Holy ground: a system no V20 book has

None of the V20 books here has a holy-ground system:
- **V20 core:** no holy-ground rules at all.
- **HH2:** mentions holy ground only inside the Ecumenist Merit and one relic.
- **V20 Dark Ages:** comes closest. A *place* can be a **Holy Artifact** rated
  1-5, and that rating adds to the Faith of someone using it (V20 DA p. 396).

This book has a full system (TI pp. 85-88):
- **Ratings** run 1-10, built from five factors: antiquity, numbers of the
  faithful, piety, epiphany, and *numina loci*.
- **Sample ratings:** a devout small-town church 1, the National Cathedral 3,
  Notre Dame 7, Mont-Saint-Michel 8, St. Peter's and four other "most sacred"
  sites 10.
- **Fallow ground** has separate latent and active ratings.
- **Desecration** rolls can lower a site's rating.
- **Effects by creature:**
  - A vampire turned back by a Faithful Inquisitor can't walk the ground. If
    she persists, she must pass a Courage roll or flee in frenzy. An
    invitation from the faithful, or her own Faith in that religion, lets her
    in.
  - Werewolves' Rage difficulty rises by the site's rating.
  - Mages face the combined Faith as countermagick.
  - Wraiths are warded.
  - Demons can barely enter.
- **Cenaculum churches** are bought from failing parishes.

It plugs straight into V20. The vampire's "Courage roll or flee in frenzy" is
V20's Rötschreck in all but name.

### 7. Torture: two systems doing one job

- **This book** (TI pp. 83-85):
  - Each turn the torturer rolls Manipulation + Torture against the victim's
    Willpower. Each success strips a point of Willpower, and the victim
    breaks at zero.
  - An instrument table gives each device's damage dice and maximum damage,
    from the Kranz to the Rack and "the Madonna."
  - The victim rolls Willpower (difficulty 6 + the torturer's Manipulation)
    each time she's hurt, or spends Willpower to stay silent.
  - Methods are given for holding starved vampires and silver-shackled
    werewolves.
- **V20 and V20 Dark Ages** (V20 p. 274; V20 DA p. 339): violent
  interrogation is Manipulation + Intimidation, resisted by the subject's
  Stamina + 3 or Willpower, whichever is higher. Each turn costs the subject a
  health level (physical torture) or a temporary Willpower point (mental
  torture).

The moral cost differs by setting:
- **This book:** Conscience difficulty 5, 7 or 9 for threats, beatings or
  instruments. It adds that *medieval* Inquisitors "might not have to make
  Conscience rolls," because torture was ordinary legal procedure then (TI p.
  73).
- **V20 modern nights:** Bauer has reinstated torture as policy (HH2 p. 159;
  V20 p. 378). V20 adds that torture is eroding the Society's True Faith (V20
  p. 379).
- **V20 Dark Ages:** a Faithful character who commits an act that "builds the
  darkness" makes a Conscience roll at difficulty 9 or loses a level of True
  Faith (V20 DA p. 394). Whatever the era excuses, Faith may not.

### 8. Relics: same names, different numbers

This book's relics add their own Faith rating (usually 1-3) to the bearer's
(TI p. 89). A Kindred who grabs one takes aggravated damage; roll the relic's
Faith at difficulty 6. Five successes on a Strength roll (difficulty 8) shatter
it (TI p. 90).

HH2 reprints eight of the nine relics, retuned for V20 (HH2 pp. 158-159):

| Relic | *The Inquisition* (TI pp. 90-91) | *Hunters Hunted II* (HH2 pp. 158-159) |
|---|---|---|
| Ring of Chrysostom • | +1 Faith | Grants the effects of True Faith •, and counts as a Christian holy symbol |
| Franciscan Aspergill(um) •• | Raises *werewolves'* frenzy difficulty by 2; +1 Faith | Calms *vampiric* frenzy and madness for an evening; +1 dot for the Faithful |
| Martyr's Fire ••• | No wound penalties within 25 ft, for those with Faith | Same, for anyone in the light |
| Byzantine Thurible ••• | Reveals wraiths; room counts as Faith 1 | Reveals wraiths; room's Faith +1 |
| Eunuch's Scapular •••• | Immune to Presence | Same |
| Crusader's Sword ••••• | +1 damage die per Faith success. Aggravated *only for the Faithful*. Grants Iron Will (this book's version). +1 Faith | +1 die on True Faith rolls. Aggravated to supernaturals. Grants Iron Will (V20's weaker version) |
| Keys of Leopold ••••• | Wits + **Faith** vs. Willpower; successes = turns immobile. User pays 1 Willpower. +2 Faith | Wits + **Conscience** vs. permanent Willpower. No Faith needed and no Faith bonus. The wording on draining Willpower is ambiguous |
| Dagger of Thorns ••••• | +3 Faith. Aggravated at Strength +1 whatever the wielder's Faith. 1 blood point per successful attack | +1 True Faith dot even to the faithless. Aggravated. 1 blood point per strike, even without damage |
| Dolorous Nail (unrated) | Lost since the 14th century; powers unknown | Not in HH2 |

HH2 adds seven new items: Eye of the Hour-Glass, Mentat Stones, Orb of Ulain,
Shadow Cloak, Griffin's Ring, Garou's Claw, and Silver Chalice. **V20 Dark
Ages** treats relics as **Holy Artifacts** rated 1-5. They add to the user's
Faith, up to an effective 10. They can't be manufactured and "must happen
spontaneously" (V20 DA p. 396). This fits this book's remark that recent
attempts to forge new reliquary weapons have failed (TI p. 89).

### 9. Rules this book takes from books outside this library

- **Wraith rules:** possession and Fetters (TI pp. 65, 68), from *Wraith:
  The Oblivion*. HH2's rebuilt Via Necromantiae avoids them.
- **Demon ranks** in Via Geniorum (TI pp. 64-65), from *The Book of Madness*.
  HH2's true-names version replaces them.
- **Broadsword stats** for the Crusader's Sword, from *The Vampire Players
  Guide*. HH2 already points to V20's sword (printed p. 280).
- **Psychic powers.** This book doesn't cover them. HH2's Psychic Phenomena
  Paths are the V20 source.

### 10. Setting differences between this book and V20 (not rules, but they matter at the table)

- **Leaders.** The 1995 Inquisitor-General is **Amelio Carpaccio**; V20 calls
  him Amelio **Vittore** and has him felled by a stroke. **Ingrid Bauer** is
  only Austrian Provincial here, secretly torturing; in V20 she is
  Inquisitor-General and has made torture policy, purged Kindred spies and
  sympathizers, and opened combat colleges (TI pp. 26, 108-109; V20 pp.
  378-379; HH2 p. 159).
- **Membership.** Here full members must be Catholic. Other faiths, "usually
  only Protestants," get a partial membership outside the hierarchy (TI p.
  23). V20 calls the Society "primarily (but no longer exclusively)" Catholic
  and "interfaith" (V20 p. 378).
- **The Order of Saint Joan** is autonomous but cooperative here. HH2 has its
  Convent of Chartres gone silent in a standoff with Bauer.
- **Camarilla founding.** This book puts it in 1486 (TI p. 18).
  `v20-lore-clans` has it organized in 1435 with its first Conclave in 1486.
- **Golconda.** This book's Faith-10 miracle can turn a vampire mortal or
  grant Golconda (TI p. 72). V20 treats Golconda as something "None can say
  exactly what [it] is" (V20 p. 38), with its own discussion at V20 pp.
  307-308. Keep this miracle as a one-time story event, not a rule players can
  aim for.
- **Leopold of Murnau** is told differently here and in `dark-ages-inquisitor`.
  See conflict 11 and `library_index.md`.

### 11. V20 Dark Ages: the Society in its own past

V20 Dark Ages' default year is **1242** (V20 DA p. 15). By this book's
history (TI pp. 15-16, 106-107):
- Leopold of Murnau founded his society in **1231**, in secret, with a
  dispensation from Gregory IX.
- He lives until **1255**, so a 1242 chronicle falls in his lifetime.
- The Society is about a decade old.

This book recommends exactly that setting: "Players could easily play the
disciples of Leopold, or the Society's first members" (TI p. 79). V20 Dark
Ages agrees in outline:
- "The Catholic Church has an Inquisition arm which deals specifically with
  rooting out and burning vampires" (V20 DA p. 392).
- Mendicant friars are "the kernel of the Inquisition," and the Cathar
  persecution is under way (V20 DA p. 408).

But **`dark-ages-inquisitor` portrays the same decades differently**, and
this library keeps the two accounts separate:
- An Inquisition already run by Cardinal Marzone since 1208.
- Leopold von Murnau as one of its members rather than its founder.

Pick one for the table; see `library_index.md`'s points of disagreement. If
you use DA:I's Inquisition, this book's Society can be a younger, secret
circle within or beside it.

What exists when, by this book's account:

| Period | The Society, per *The Inquisition* |
|---|---|
| 5th century – 1488 | The **Order of St. Michael** (Michaelites). Antonius builds his basilica in Rome in A.D. 413. By 1450 fewer than a dozen monks remain (TI pp. 14, 31) |
| 1231 – 1255 | **Leopold's society**: secret, tiny, under Gregory IX. Leopold is sent against the Cathars in 1224 and is killed in 1255 by a vampire's human servant. Innocent IV approves torture in 1252. The **Keys of Leopold** date from Leopold's death. **Crusader's Swords** come from "the early days of the Society" (TI pp. 15-16, 90, 106-107) |
| 14th century | The **Dolorous Nail** is stolen from Jerusalem (TI p. 91) |
| After 1453 | The **Byzantine Thurible** reaches Rome after Constantinople falls (TI p. 90) |
| to 1484 | No more than **15** members (TI p. 18) |
| 1484 – 1488 | *Summis Desiderantes*. Kramer and Sprenger revive the Society. The *Malleus* appears (dated 1486 on p. 18, 1489 on p. 38). In 1486 the pope grants the Society money, property and relics (TI p. 88). By 1488 there are 100+ members, reorganized under the first **Inquisitor-General, Matteo Severus**, at **San Michele's** in Rome. The Michaelites are absorbed, women gain full membership, the Sisterhood of Saint Claire is incorporated, and the Order of Saint Joan is approached (TI pp. 16, 18-19, 24) |
| Late 15th – 16th century | From 1488 Severus hires **Condotierri** mercenaries, who are later made Inquisitors after a pay dispute (TI p. 19). A Society member sails with **Columbus** (TI p. 79). **Theurgy is admitted in 1523** after Augustus Gracian's proposal (TI pp. 62-63). The Jesuits are founded in 1540 (TI p. 35). The **Cologne Cenaculum** defects to the Lutherans "in the late 16th century" (TI p. 29). Calvin's followers burn the head of the Society's Geneva branch as a witch (no date given, TI p. 29) |
| 1658 – 1659 | The **Florentine Heresy** and **Decree** (TI pp. 19-21). Before this there is no Sanbenito sect and no formal ban on believing supernaturals can be saved |
| Late 18th century | The **Children of Lazarus** form. The Office of the Censor's purge for quislings begins (TI pp. 21, 46) |
| No date given | Gladius Dei, the Office of the Censor as an institution, and most sects |

Practical notes for a V20 Dark Ages table:
- **Theurgy before 1523** is unsanctioned by the Society's own history. A
  Theurgist Inquisitor in 1242, or in 1500, is practicing what the Society
  still calls witchcraft.
- **Holy ground** is a Holy Artifact place in V20 Dark Ages' terms. Cap a
  site at 5 if you want to stay inside that system. This book's own sample
  sites are modern assessments; it notes that sites such as Hagia Sophia
  "may have once had" a rating of 10 that faded with disuse (TI p. 87).
- **The Cenaculum appendix** assumes 1995 money and technology: typewriters,
  fax machines, a LAN, a mid-sized car. Keep its Faith ratings and retainer
  counts, and replace the money, security, technology and transport with
  period equivalents. DA:I's Chapter-House Background is a ready-made model.
- **Mortals in V20 Dark Ages** follow the Road of Humanity: that book's
  sample mortals list "Road: Humanity N" (V20 DA pp. 388-392). True Faith is
  tied to Road 7, not Humanity 9.
- **Weapons.** V20 Dark Ages stats no gunpowder weapons, and nor does any
  other book in this library. Firearms in a 15th- or 16th-century chronicle
  are a house rule.

## A conversion package

### For a V20 modern-nights chronicle

**Character creation: use as printed.** This book's mortal budget already
equals V20's own ghoul and mortal rules. Price Virtues at 2 and Humanity at 1,
from V20's ghoul table, since this book omits them. For tougher hunters, use
HH2's 13/9/5 Abilities instead.

**Abilities: convert with the table in conflict 3.** Keep Homiletics,
Inquisition Lore, Torture and similar as V20 Hobby Talents, Professional
Skills or Expert Knowledges. Don't invent new core Abilities.

**True Faith: player characters use a V20 ladder; this book supplies the
saints.**
1. **Player characters** use HH2's True Faith Path (1-5, max 1 at start,
   story-awarded) or V20's 7-point Merit. Don't use both.
2. **NPCs rated 6-10** use this book's Beatific rules and miracle menu. That
   is the "one in a billion" saint V20 core itself allows for (V20 p. 381).
   Leave the Faith-10 "cleanse the Embrace or grant Golconda" miracle as a
   one-time story event.
3. **Damage:** use V20's *aggravated* damage per success for a holy symbol's
   touch.
4. **Willpower:** use HH2's +1 Willpower per Faith dot *or* this book's
   Faith-for-Willpower substitution, not both.
5. **Prerequisite:** keep Humanity 9.
6. **Import freely:** blessings, blessed items, faith healing, holy days,
   pooled Faith (with HH2's version of the Ecumenist Merit), and Faith against
   mages and wraiths. V20 has nothing they overlap with.

**Theurgy: use HH2's Numina framework and its two rebuilt Ways.** Price at 7
freebies per dot and current ×7 XP.
- Via Medicamenti = Path of Healing.
- Via Oraculi = Path of Divination.
- Via Geniorum and Via Necromantiae: HH2's graded versions.
- **Via Ignis:** keep this book's holy-fire version as a Hedge Magic Path
  rather than HH2's Pyrokinesis, so a Theurgist stays a single-class Numina
  user.
- **Rituals:** this book's ritual-purchase rule (one Ritual per dot, extra
  Rituals 3 freebies) applies only if you use this book's ungraded Ways.
- **Restrictions:** keep this book's Weak Willed bar on Theurgy. Under Bauer,
  Theurgists must register, and HH2's Sanctioned Witch Merit marks the
  licensed ones.

**Backgrounds.**
- Status and Mob as in HH2.
- Relic → HH2's **Reliquary**, using HH2's tier order and its rules for
  splitting and losing dots.
- **Cenaculum:** keep this book's appendix. Scale the 1995 stipends to
  Resources, and update the technology.
- Keep this book's Retainers rules: 10 freebies; Councillor rank for
  Society-funded retainers.

**Merits & Flaws.**
- Use HH2's text wherever HH2 reprints a trait.
- Resolve the three collisions (Iron Will, Natural Leader, Light Sleeper)
  explicitly. The simplest fix is to rename this book's Light Sleeper (e.g.
  "Short Sleeper").
- Pick one price for Clear Sighted. HH2's 5 points is the middle of the three
  printed costs (3, 5, 6).
- Treat the near-equivalents in conflict 5's table as either/or, not both.
- Cap Flaws at 7 points.

**Holy ground and torture.**
- **Holy ground:** import this book's system unchanged.
- **Torture:** use V20's Manipulation + Intimidation roll as the engine. Add
  this book's instrument table as the damage source, and its 5/7/9 Conscience
  difficulties as the moral cost. Optionally, use V20 p. 379's note that
  torture erodes True Faith as a reason to make Faithful torturers roll after
  each session.

**Relics.** Use HH2's statistics. They're keyed to V20 rules, such as V20's
Iron Will and V20's sword. Use this book's text for the Dolorous Nail and for
any relic HH2 dropped.

### For a V20 Dark Ages chronicle

**Character creation.**
- **Budget:** the same 6/4/3, 11/7/4, 21-freebie mortal budget. V20 Dark
  Ages itself prints only the vampire budget.
- **Morality:** mortals take the Road of Humanity instead of a Humanity
  rating.
- **Abilities:** convert to V20 Dark Ages' list with the table in conflict 3.
  Theology carries most of the clerical knowledge, and Literacy is a 1-point
  Merit worth giving any ordained Inquisitor.

**True Faith: use V20 Dark Ages' own trait.**
- 1-5, free with Storyteller approval, max 1 at start.
- Lost below Road 7.
- +1 Willpower per dot.
- Above 5: NPC saints can use this book's Beatific rules. V20 Dark Ages
  already lets Holy Artifacts carry the Faithful to an effective 10, so a
  Faith 6+ figure fits its scale.
- Torture or other acts that "build the darkness" call for V20 Dark Ages'
  difficulty-9 Conscience roll to keep Faith.

**Theurgy: import HH2's Numina Paths**, since V20 Dark Ages has no mortal
hedge magic. Date it carefully: Theurgy only enters the Society in 1523.
Before then, a Theurgist Inquisitor is the Society's own definition of a
heretic.

**Relics and holy ground: treat both as Holy Artifacts.** Use this book's
relic Faith bonus, capped at 5, as the artifact rating. Use this book's
holy-ground ratings for places, capped at 5 if you want to stay inside V20
Dark Ages' scale. Keep this book's Desecration and Fallow Ground rules; V20
Dark Ages has nothing like them.

**The Society's shape: use the era table in conflict 11.**
- **A 1242 game:** Leopold's secret band of Dominicans, a handful of relics,
  no Condotierri, no Inquisitor-General, no San Michele's.
- **A 16th-century game:** the reorganized Society of 1488. It has an
  Inquisitor-General, San Michele's, Condotierri lances, the Order of Saint
  Joan as ally, and the Sisterhood of Saint Claire. From 1523 it has
  sanctioned Theurgists. It faces the Reformation's breakaways (Cologne,
  Geneva). It has no Sanbenito, no Florentine Decree and no Children of
  Lazarus yet.
- **Torture.** This book dates papal approval of inquisitorial torture to
  1252 (TI p. 15). In a 1242 game it is not yet sanctioned procedure; by the
  16th century it is routine. Either way:
  - this book says medieval Inquisitors may skip Conscience rolls for it (TI
    p. 73);
  - V20 Dark Ages' True Faith rule still applies to the Faithful.

## Optional lore hooks

- **Leopold's lifetime (1231-1255).** A 1242 V20 Dark Ages chronicle can put
  the player characters among "the disciples of Leopold" (TI p. 79).
  - **The Cathars:** this book sends Leopold against them in 1224 and guesses
    the Society first met werewolves during their persecution (TI pp. 40-41,
    106). V20 Dark Ages has Cainites hiding among the Cathars, mostly on the
    Road of Heaven, and mentions the mass burning of 1244 (V20 DA p. 408).
  - **Leopold's death:** this book has him killed in 1255 by a vampire's
    human servant, with five Inquisitors dying to destroy the pair (TI p.
    107). That is a ready-made climax.
- **1486, "the dawn of the Masquerade."**
  - This book's narrator claims "the Inquisition is responsible for the
    Masquerade itself" (TI p. 39) and dates the Camarilla to the year of the
    *Malleus* (TI p. 18).
  - The book's Renaissance era hook calls the period the Society's
    "adolescence" (TI p. 79).
  - Ludovico, the vampire who receives Chapter One's letter, "lived
    through… the founding of the Camarilla" (TI p. 13). In a 15th- or
    16th-century chronicle he can be met as a younger Kindred.
- **The 1523 Theurgy debate.** A 16th-century chronicle can open with
  Augustus Gracian on trial in a private Council. The proposal "provoked a
  debate that included… suggestions that Augustus himself be sent to the
  stake" (TI pp. 62-63).
- **The Reformation.** The Cologne Cenaculum defects (TI p. 29). The head of
  the Society's Geneva branch is burned *as a witch* by Calvinists (TI p.
  29).
  Both give a Society chronicle a Protestant antagonist who is not a vampire.
- **Modern nights: the Iron Maiden's rise.** This book's secret Viennese
  torture chamber (TI p. 108) is the seed of V20's official torture policy.
  A chronicle set between 1995 and V20 can play out Carpaccio/Vittore's
  stroke and Bauer's purge.
