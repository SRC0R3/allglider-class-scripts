# Paladin - Changelog

Newest version first. The scripts contain code only, all changes are listed here.

## v0.1.0 (level 1)

- [NEW] Full 1-60 Retribution leveling profile for a Human paladin, built on the Priest/Druid template. Replaces the AllGlider stock draft v1.0.0 (now `archive/paladin-v1.0.0-stock.ogc`, not published).
- [NEW] Seal logic: Seal of Righteousness until Seal of Command (Retribution talent) is on a bar, then Seal of Command (`useCommand`). One seal at a time, recast as soon as it is gone (pull and combat). Judgement only while a seal is up.
- [NEW] Combat: Judgement, Hammer of Wrath below 20% target health (44), Hammer of the Righteous on adds (40), Holy Strike on cooldown (6). Exorcism only with `useExorcism` (undead and demons only in Classic, wasted GCD otherwise).
- [NEW] Mana reserve `healReserve` (25%): Judgement, Holy Strike and the other damage spells stop below it, so a heal always works. Auto attack and the seal go on.
- [NEW] Heals: Flash of Light below 55% in combat (Holy Light before 20), emergency heal below 35%, Holy Light when Divine Shield or Divine Protection is up or the target is stunned. Holy Light in rest below 70% above 50% mana, before eating.
- [NEW] Emergency: health potion / healthstone (`Wait(120)` and inventory check), Lay on Hands below 15%, Divine Shield below 20% and Divine Protection below 30% (both with a Forbearance check), Hammer of Justice below 45% to stun and heal, mana potion.
- [NEW] Hammer of Justice as interrupt on a casting target (`useHoJInterrupt`), `Wait(2)`.
- [NEW] Self dispel in combat, buffs and rest: Cleanse (42) on poison, disease or magic, Purify (8) on poison or disease until Cleanse is learned. Blessing of Freedom when rooted or snared.
- [NEW] Buffs: Retribution Aura (16), Devotion Aura until then, Blessing of Might (Blessing of Wisdom with `useWisdom`), each with `Wait(30)`.
- [NEW] Rest thresholds 60 / 30 / 90 / 75, Eat / Drink only with food or water in the bags, `Wait(20)` and Food/Drink/Refreshment checks.

---

© 2026 Shen Rulλng | Made for [AllGlider](https://www.allglider.com/)
