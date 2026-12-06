<div align="center">

# ⚔️ AllGlider Class Scripts

**Level-adaptive combat classes for [AllGlider](https://www.allglider.com/) 2.0 by Shen Rulλng**

![AllGlider](https://img.shields.io/badge/AllGlider-2.0-2b6cb0?style=for-the-badge)
![OGScript](https://img.shields.io/badge/OGScript-.ogc-6b46c1?style=for-the-badge)
![WoW Forever](https://img.shields.io/badge/WoW%20Forever-1.60.1-c05621?style=for-the-badge)
![Classes](https://img.shields.io/badge/classes-6-2f855a?style=for-the-badge)

</div>

---

## 📦 Classes

| Class | Version | Style | File | Changelog |
| ----- | ------- | ----- | ---- | --------- |
| 🐻 **Druid**   | `v1.2.3` | Caster, Bear and Cat hybrid      | [`druid-v1.2.3.ogc`](classes/druid/2.0-testing/druid-v1.2.3.ogc) | [Changelog](classes/druid/CHANGELOG.md) |
| 🏹 **Hunter**  | `v2.0.5` | Ranged + melee with pet          | [`hunter-v2.0.5.ogc`](classes/hunter/2.0-testing/hunter-v2.0.5.ogc) | [Changelog](classes/hunter/CHANGELOG.md) |
| 🧊 **Mage**    | `v1.0.3` | Frost caster, conjures food and water | [`mage-v1.0.3.ogc`](classes/mage/2.0-testing/mage-v1.0.3.ogc) | [Changelog](classes/mage/CHANGELOG.md) |
| 🛡️ **Paladin** | `v0.1.0` | Retribution, seals and self-heals | [`paladin-v0.1.0.ogc`](classes/paladin/2.0-testing/paladin-v0.1.0.ogc) | [Changelog](classes/paladin/CHANGELOG.md) |
| ✨ **Priest**  | `v1.1.1` | Wand and Shadow leveling, heals itself | [`priest-v1.1.1.ogc`](classes/priest/2.0-testing/priest-v1.1.1.ogc) | [Changelog](classes/priest/CHANGELOG.md) |
| 🔥 **Warlock** | `v1.5.6` | Destruction with pet and shards  | [`warlock-v1.5.6.ogc`](classes/warlock/2.0-testing/warlock-v1.5.6.ogc) | [Changelog](classes/warlock/CHANGELOG.md) |

All scripts grow with the character from level 1: spells that are not learned yet are skipped, new ranks are picked up from the action bar.

---

## ✨ Highlights

### 🐻 Druid
- **Smart form logic**: Caster until level 15, Bear from 16, Cat for single targets from 20, back to Bear when adds join
- **No form flipping**: leaves a form only to heal or rest, with a health gap so it does not shift back and forth
- **Mana reserve**: keeps mana for a heal instead of spending it all on Wrath and Moonfire
- Self-buffs (Mark of the Wild, Thorns) without recast loops
- **Cleansing**: removes poisons and curses on itself (Cure Poison, Abolish Poison, Remove Curse) once learned

### 🏹 Hunter
- **Dead-zone handling**: ranged rotation outside 8 yd, melee rotation inside the Auto Shot dead zone
- **Kiting**: sends the pet first, steps back out of melee while the pet holds the mob
- **Pet care**: Mend Pet in combat and as an emergency, Call / Revive Pet when needed
- **Disengage** when the mob turns on the hunter, Multi-Shot on adds

### 🧊 Mage
- **Frost leveling rotation**: Frostbolt, Ice Lance on frozen targets, Frost Nova and Cone of Cold when mobs reach melee
- **Own supplies**: conjures food, water and mana gems, rests on them
- **Mana care**: wand at low mana, Evocation and the Troll racial Rapid Regeneration
- **Polymorph on adds**: a second attacker is turned into a sheep, the first one is killed alone (`usePoly`)
- 🧪 Tested from level 1 to 10, new versions follow while leveling

### 🛡️ Paladin
- **Seal upkeep**: Seal of Righteousness, Seal of Command once the talent is on a bar, Judgement only with a seal up
- **Retribution leveling**: Judgement and Holy Strike on cooldown, Hammer of Wrath on low targets, Hammer of the Righteous on adds
- **Mana reserve for heals**: Flash of Light / Holy Light in combat and rest
- **Safety net**: Divine Shield, Divine Protection (Forbearance aware), Hammer of Justice stun to heal, Lay on Hands
- Aura and blessing upkeep, Purify / Cleanse on itself, Blessing of Freedom when rooted
- 🧪 New, testing starts at level 1

### ✨ Priest
- **Wand leveling**: Shadow Word: Pain and Mind Blast, then the wand takes the mob down for Spirit Tap
- **Early heals with a mana reserve**: Renew, Power Word: Shield (Weakened Soul check), Flash Heal / Lesser Heal
- **No wand yet**: Smite down to a small mana reserve, then melee
- Fortitude and Inner Fire upkeep, Shadowform when learned, Psychic Scream off by default
- 🧪 Tested from level 1 to 6, new versions follow while leveling

### 🔥 Warlock
- **Destruction leveling rotation** that scales with the character level
- **Pet management** including Voidwalker Sacrifice in emergencies
- **Soul Shard economy**: keeps a shard reserve in the bags
- **Anti-gank defense** and protection against interrupted casts

### ⚙️ All classes
- 🎲 **Humanizer**: random reaction delays in combat
- 👀 **Discreet AoE**: no AoE spells while other players are nearby
- 🍞 **Clean rest phase**: eats and drinks only when food and water are in the bags
- 🧪 **Emergency rules**: potions and healthstones at low health
- 🔧 **Tunable**: every threshold sits in the `settings` block at the top of the script

---

## 🚀 Quick start

1. Download the script for your class from the `stable` branch.
2. Copy it into the AllGlider `data/classes/` folder and rename it to the class name, e.g. `warlock.ogc`.
3. Put your spells on any visible action bar and start AllGlider.

---

## 🌿 Branches

| Branch    | Content |
| --------- | ------- |
| `stable`  | ✅ Tested in game. Use this branch for releases. |
| `testing` | 🧪 Work in progress. New versions land here first. |

Older versions are in the `archive/` folder of each class.

## 🔢 Versioning

Files are named `<class>-v<MAJOR>.<MINOR>.<PATCH>.ogc`. MAJOR.MINOR is the character level the script was last updated for (level 15 = `1.5`, level 20 = `2.0`), PATCH is the revision at that level.

---

## 🤖 About AllGlider

[AllGlider](https://www.allglider.com/) is a WoW bot for Windows and Linux that runs beside the game. Some of what it does:

- 🧭 **Pathfinder**: walking routes calculated from the game's own terrain, keeps to the roads on long trips
- 📜 **Questing**: takes, does and hands in quests on its own
- ⛏️ **Grinding & gathering**: fights, loots, skins, picks herbs and mines ore in your area
- 💰 **Vendor trips**: sells and repairs when the bags are full, then returns to the spot
- 🗺️ **Radar**: live minimap with routes, mobs, nodes and No Go zones
- 👥 **Party play**: two to five bots as one group, or bots following you
- 📱 **Remote dashboard** and REST API to watch the bot from any device

The combat part, which rotation to play and when to heal, rest or run, comes from class scripts like the ones in this repository.

More at [allglider.com](https://www.allglider.com/)

---

<div align="center">

© 2026 **Shen Rulλng** | Made for [AllGlider](https://www.allglider.com/)

</div>
