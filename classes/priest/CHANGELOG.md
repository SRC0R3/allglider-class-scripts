# Priest - Changelog

Newest version first. The scripts contain code only, all changes are listed here.

## v1.1.1 (level 11)

- [NEW] Pull: Holy Fire as opener outside Shadowform (`useHolyFire`, from 20), Mind Blast then follows in combat. Smite only while neither is learned.
- [NEW] Combat: Silence on a casting mob (talent), Vampiric Embrace with `HasMyDebuff` (talent, 30), Shadow Word: Death below `deathHealth` while own HP is above `deathSelfHealth` (32).
- [NEW] Self dispel outside Shadowform, in combat and in rest: Abolish Disease (Cure Disease before 32) on `Debuff.Disease`, Dispel Magic on `Debuff.Magic`, each with `Wait`.
- [NEW] Buffs: Divine Spirit, Shadow Protection and Fear Ward, each with `Wait(30)`.
- [NEW] Emergency: leaves Shadowform below `leaveShadowform` (30%) so Flash Heal / Lesser Heal can be cast, combat goes back into the form above 60%.
- [NEW] Adds: Power Word: Shield already below `shieldAddsHealth` (80%), Mind Flay also with a wand, Psychic Scream (only with `useScream`) also at 2+ adds below 50%.

## v1.1.0 (level 11)

- [CHG] Level up to 11. No new trainer spells at 11 (next: Inner Fire at 12). Rules unchanged.

## v1.0.0 (level 10)

- [CHG] Level up to 10. New trainer spells: Mind Blast and Resurrection at 10, Renew and Fade at 8 (trained by the bot itself). Mind Blast is already the pull and a combat spell. Rules unchanged.

## v0.8.0 (level 8)

- [CHG] Level up to 8. New trainer spells: Renew (already in the script) and Fade (not used solo).
- [NEW] Rest: Lesser Heal below `restHealHealth` (70%) when mana is above `restHealMana` (40%), so the priest heals up instead of only waiting. While Renew is on a bar, Lesser Heal only below 50%. Never while eating or drinking.

## v0.6.0 (level 6)

- [CHG] Level up to 6. New trainer spells since 2: Shadow Word: Pain (4), Lesser Heal rank 2 (4), Power Word: Shield and Smite rank 2 (6). All already in the script. Rules unchanged.

## v0.2.0 (level 2)

- [CHG] Level up to 2. New trainer spell: Power Word: Fortitude (already in buffs, needs a bar slot). Rules unchanged.

## v0.1.0 (level 1)

- [NEW] Level 1-60 leveling profile for a wand and Shadow priest (Discipline/Shadow hybrid: Wand Specialization and Spirit Tap first, then Shadow).
- [NEW] Pull: Power Word: Shield before the opener (`shieldPull`, above `shieldPullMana`), Mind Blast as opener, Smite while Mind Blast is not on a bar, then Shadow Word: Pain.
- [NEW] Combat: Shadow Word: Pain and Devouring Plague with `Wait(4)` and `HasMyDebuff`, Mind Blast above `wandHealth`, then the wand until the mob dies (Spirit Tap on the killing blow). Without a wand: Smite down to `smiteReserve`, then melee.
- [NEW] Heals: Renew below 70%, Power Word: Shield below 60% (Weakened Soul check), Heal under the shield, otherwise Flash Heal / Lesser Heal below 50%. No damage spells below `healReserve`.
- [NEW] Emergency: Will to Survive (Human racial) on stun, fear, polymorph or root; Desperate Prayer; Shield; Flash Heal / Lesser Heal below 35%; health and mana potions with `Wait(120)` and a bag check. Psychic Scream only with `useScream = true` (off by default, fleeing mobs pull more).
- [NEW] Buffs: Power Word: Fortitude, Inner Fire, Shadowform, each with `Wait(30)`. Heals and Smite are skipped in Shadowform.
- [NEW] Rest: Renew out of combat, Eat and Drink only with food and water in the bags.

---

© 2026 Shen Rulλng | Made for [AllGlider](https://www.allglider.com/)
