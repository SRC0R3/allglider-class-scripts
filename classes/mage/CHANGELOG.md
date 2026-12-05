# Mage - Changelog

Newest version first. The scripts contain code only, all changes are listed here.

## v1.0.3 (level 10)

- [NEW] Polymorph on adds from the test builds v1.0.0-testing to v1.0.2-testing, now in the normal version. Turn it off with `usePoly = false`.

## v1.0.2 (level 10)

- [NEW] Polymorph on adds (test, `usePoly`, `polyHealth`): with a second attacker the mage tabs (`Target.Next`) to the mob at full health, casts Polymorph and tabs back. No damage, wand or melee on a polymorphed target, Frost Nova only without adds.
- [FIX] v1.0.0: tabbed in circles when the sheep was the only mob, now only with `Attackers >= 1` (v1.0.1).
- [FIX] v1.0.1: Frost Nova went off next to the sheep (it does not attack, so `Adds == 0`), now also needs `EnemiesNear(8) <= 1`. Target switch for Polymorph only above 40% health.

## v0.8.2

- [CHG] Script contains code only: header and comments removed. Description, requirements, trainer list and settings are in the class notes. No rule changes.

## v0.8.1

- [CHG] Changelog moved from the script header into this file. No rule changes.

## v0.8.0 (level 6)

- [CHG] Header: rank 1 conjured food is Conjured Muffin.

## v0.5.0 (level 4)

- [FIX] Conjure Water in buffs fired once, then the engine said "gave no buff - not casting it until a buff fades" and blocked it for 20 min (18:22 to 18:44). Water and food conjuring moved to rest, as the engine doc recommends: conjure up to minWater / minFood before sitting down, while mana allows it.
- [CHG] Drink / Eat wait for the stock while mana is above conjMana, so sitting down does not cut off the conjure cast.

## v0.2.0 (level 2)

- [CHG] Rapid Regeneration: real effect is health and mana regen (2s cast), now also below 15% mana, and not while moving.
- [CHG] Trainer table from the in-game trainer list. Rank 1 of Ice Lance, Arcane Blast, Pyroblast, Arcane Wrath, Blast Wave and Ice Barrier comes from talents, this settles the source conflicts.

## v0.1.2 (level 1)

- [FIX] No spell in the whole fight, the mage stood in melee for 60s. Player.HasSpell("Frostbolt") was true while Frostbolt is not learned (doc: a name the engine cannot resolve counts as learned), so the Fireball fallback never fired, neither in pull nor in combat. All HasSpell checks now use bound("Mage.X") (the spell is on a bar): Fireball, Frost/Ice/Mage Armor, and the bought food/water fallback in rest (Eat/Drink were blocked too).
- [FIX] Auto Attack only fired at low mana. Now always when the mob is within 5 yd and no wand is shooting.
- [NEW] Rapid Regeneration in emergency below 50% HP.

## v0.1.1 (level 1)

- [NEW] Berserking (Troll racial) in combat, like Elune's Light in the druid script: once per 3 min on tough fights. Not in the catalog, name by pattern, buff name assumed "Berserking".

## v0.1.0 (level 1)

- [NEW] Full 1-60 profile on the Druid/Warlock template. Replaces the AllGlider stock draft (now archive/mage-v1.0.0-stock.ogc).
- [NEW] Frost rotation: Frostbolt, Ice Lance on frozen target or Fingers of Frost, Arcane Missiles on Missile Barrage, Frost Nova and Cone of Cold in melee, Fire Blast finisher. Fireball only while Frostbolt is not learned (level 1-3).
- [NEW] AoE: Arcane Explosion and Cone of Cold on aoeMobs (2) mobs within 8 yd, not while other players are near (stealthMode).
- [NEW] Mana: wand below wandMana, Evocation in rest and in combat, mana gems conjured out of combat.
- [NEW] Emergency: Counterspell on casting targets, Ice Barrier, Mana Shield, Ice Block, health potion with Wait(120).
- [NEW] Rest only on conjured food/water once the conjure spell is learned, bought supplies before that (level 1-5).

---

© 2026 Shen Rulλng | Made for [AllGlider](https://www.allglider.com/)
