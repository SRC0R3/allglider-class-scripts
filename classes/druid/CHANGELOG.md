# Druid - Changelog

Newest version first. The scripts contain code only, all changes are listed here.

## v1.2.3 (level 12)

- [NEW] Poison and curse cleansing with the new debuff types: `Druid.AbolishPoison` (26), `Druid.CurePoison` (14) when `Player.HasDebuff(Debuff.Poison)`, `Druid.RemoveCurse` (24) when `Player.HasDebuff(Debuff.Curse)`. In the `buffs` block out of combat and in the caster combat block after the heals, above the damage spells. Cure Poison waits while Abolish Poison is up. Not learned yet = skipped by the engine.

## v1.2.2

- [CHG] Script contains code only: header and comments removed. Description, requirements, trainer list and settings are in the class notes. No rule changes.

## v1.2.1

- [CHG] Changelog moved from the script header into this file. No rule changes.

## v1.2.0 (level 12)

- [CHG] Level up to 12. New trainer spells: Regrowth (already in the caster heals, < 55% combat / < 40% emergency), Enrage (already in the bear block, used from bearLevel 16), Revive (resurrects other players, not needed solo, not in the script). Rules unchanged.

## v1.1.0 (level 11)

- [CHG] Level up to 11, no new trainer spells. Rules unchanged.
- [FIX] Header description: Bear from 16 (bearLevel), not from 10.

## v1.0.4 (level 10)

- [CHG] Bear as main form only from `bearLevel` = 16 (user choice). Log: Bear (Maul only) needed 30-40s for a level 11 Befouled Webwood, caster 20-30s for level 10. From 16 the bear has Enrage, Bash and Swipe. Combat "back to Bear" and the out-of-combat shift use it.
- [CHG] combatRange 4.5 to 25 again, caster fights from range until 16 (v1.0.0 at 4.5 sent the caster into melee, Lunaclaw deaths). TODO for v1.6.0: combatRange back to 4.5 for the Bear.

## v1.0.3 (level 10)

- [FIX] Elune's Light clicked 4x in 7s (22:31:34-22:31:40). The buff check "Elune's Light" never matched, so the name differs. Now Wait(180) = its cooldown, the buff check stays as extra guard.

## v1.0.2 (level 10)

- [FIX] Maul pressed every 0.15-0.3s (20x in one fight). It only lands on the next swing and the rage stays up until then. Now Wait(2).

## v1.0.1 (level 10)

- [FIX] Bear Form and Dire Bear Form were both pressed in the same fight (20:41:49 BearForm, 20:41:50 DireBearForm). The engine maps both to the same stance key F6, so a second press right after a successful shift would leave the form again. Now exclusive by level: Bear below 40, Dire Bear from 40 (combat and buffs).

## v1.0.0 (level 10)

- [CHG] combatRange 25 to 4.5 (engine default, "desired fighting range"). From 10 the druid fights in Bear, which is melee only until Faerie Fire (18). With 25 the bear would stand 25 yd off a casting mob (Gnarlpine Mystic/Shaman) and do nothing. Wrath/Moonfire keep their own spell range, so the caster fallback still works in melee. the bot walks into melee in Bear and pulls with auto attack.

## v0.9.0 (level 9)

- [FIX] Moonfire spammed every 0.2-0.3s for 17s (combat assist, target fought by someone else, debuff never showed up). Combat rule now has Wait(4).
- [FIX] Player.Drink pressed every 1.5s on an empty water button (bags were empty, WaterCount still > 0). Eat/Drink now Wait(20) and `not Player.InCombat`, rest phases only.
- [FIX] Combat heals earlier: Rejuvenation < 70% (was 65), Regrowth < 55% (was 45), Healing Touch < 50% (was 40). Death at 18:28 dropped from above 65% to 21% without a heal.
- [NEW] `healReserve` (30% mana): Wrath and Moonfire stop below it so one heal is always affordable; melee auto attack goes on. Death at 18:36 had no mana left for Healing Touch at 12% HP.

## v0.8.0 (level 8)

- [NEW] Full 1-60 rewrite on the Warlock/Hunter template. Replaces the untested draft v1.0.0 (now in archive/, version number was not level based).
- [NEW] Form handling via `Player.Form` / `Form.*` and `Druid.CancelForm`. Caster rules only run in `Form.None`, Bear/Cat rules only in their form, so nothing is pressed in the wrong form.
- [NEW] Bear rotation: Demoralizing Roar, Lacerate (5 stacks), Primal Bite, Swipe on 2+, Maul, Enrage for rage, Bash on casting targets, Frenzied Regeneration and Barkskin in emergency.
- [NEW] Cat rotation: Rip at 5 CP, Ferocious Bite at 4+ CP and 70 energy, Rake, Claw, Shifting Power below 50 energy, Tiger's Fury.
- [NEW] Elune's Light (Night Elf racial) like in the hunter script.
- [NEW] Travel Form while travelling (level 30+), cancelled at travel end.
- [FIX] Rest: Eat/Drink with FoodCount/WaterCount and Food/Drink/ Refreshment guards, form is cancelled first (no eating in form).
- [FIX] Healing Touch only when not moving (old log: stuck "waiting for 0 movement speed"), heals guarded with `not Player.IsCasting`.
- [FIX] Health potion with Wait(120) and inventory check.

---

© 2026 Shen Rulλng | Made for [AllGlider](https://www.allglider.com/)
