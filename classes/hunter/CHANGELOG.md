# Hunter - Changelog

Newest version first. The scripts contain code only, all changes are listed here.

## v2.0.5

- [CHG] Script contains code only: header and comments removed. Description, requirements, trainer list and settings are in the class notes. No rule changes.

## v2.0.4

- [CHG] Changelog moved from the script header into this file. No rule changes.

## v2.0.3

- [NEW] Disengage (level 20, threat drop, 5 yd) only when it gets tight: mob in melee attacks the player, player below `disengageHealth` and the pet is alive, so the pet takes the mob back (mainly before Feign Death at 30). Disengage on WoW Forever: "reducing threat. Disables auto-attack" (warcraftforever), no leap.
- [FIX] Comment "Mongoose Bite / Counterattack ..." back above the Mongoose Bite rule (sat above Raptor Strike since v2.0.2).

## v2.0.2 (level 20)

- [FIX] Pet tanks first. Log: Auto Shot, Serpent Sting and Aimed Shot went off right after sending the pet, the mob ran to the hunter (Concussive Shot fired because the pet had no aggro) and 5 of 6 fights ended in melee. Now with a living pet the pull only sends the pet, and the ranged group waits until the pet has aggro (`Pet.HasAggro`), unless the mob already attacks the player. Without a pet (below 10 / pet dead) the pull opens with Hunter's Mark and Serpent Sting as before. `petFirst = false` restores the old behavior.
- [CHANGE] Raptor Strike before Mongoose Bite: Mongoose Bite was pressed every 1.5s although it only works after a dodge.

## v2.0.1 (level 20)

- [FIX] Pull block is only the opener now: Pet.Attack, Hunter's Mark, Serpent Sting. Auto Shot, Aimed Shot and the melee part are gone from `pull` (dev: Auto Shot and melee rules in `pull` held the rotation back). Combat starts Auto Shot. If the mob is already in melee, the engine opens with the combat rules.
- [FIX] `not Player.IsCasting` removed from the ranged group and from the instant shots. Log: after Auto Shot started, no other skill fired for 6-14 s and the rotation only ran while Auto Shot was off (after the step back). Most likely the repeating Auto Shot counts as casting. Aimed Shot, Sniper Shot, Multi-Shot and Auto Shot keep the check, an instant during a cast just fails in the client.

## v2.0.0 (level 20)

- [FIX] Aspect buff names on WoW Forever: Hawk = "Guardian of the Eagle" (wclbox), Monkey = "Monkey Guard" (wclbox + warcraftforever). The Hawk rule never saw Hawk as active and the Monkey rule cast Monkey over Hawk, so the two aspects kept replacing each other out of combat. All aspect rules now check both names. Cheetah buff name not found.

## v0.5.3 (level 20)

- [FIX] Pull only within `combatRange` (30 yd). Hunter's Mark has 100 yd range, so the pull fired far away, sent the pet and the bot just stood there.
- [FIX] Hunter's Mark rate-limited with `Wait(20)` in pull and combat. It was cast over and over and used up the mana that Aimed Shot / Arcane Shot need (both gated by mana). whether `Target.HasDebuff("Hunter's Mark")` sees the debuff at all.
- [FIX] Serpent Sting at every level (was only up to level 9 / elites), `Wait(10)` as a safety in case the debuff name differs.
- [NEW] Step back out of the dead zone when the pet holds the mob: `player.WalkBackward(backStep)` if the target is closer than 8 yd, the pet has aggro and no mob targets the player. Then the ranged rotation takes over (`kiteBack`, default on). the bot may walk into other mobs.
- [REMOVED] Pet Growl/Bite/Claw rules and `petTaunt`: pets use their abilities on autocast by themselves (dev). Pet.Attack stays.

## v0.5.2

- [FIX] Monkey buff may be called "Monkey Guard" on WoW Forever (wclbox, build 1.60.1.71139), not "Aspect of the Monkey". The Monkey rule and the Hawk rule now check both names, so the bot does not recast (and possibly toggle off) an active Monkey. buff tooltip.

## v0.5.1

- [FIX] Aspect of the Monkey without `Player.HasSpell`: it now only checks that Hawk is not active. Hawk comes first in the rule order, so from level 10 Hawk wins. Reason: in the 1 h quest log (no manual input) Monkey was never cast, so the `if Player.HasSpell(...) else` branch or `HasSpell` itself did not work as expected.

## v0.5.0 (level 5)

- [FIX] Aspects without `if/else`: Monkey now checks `not Player.HasSpell("Aspect of the Hawk")` itself. In the log Monkey was never cast (maybe already active by hand).

## v0.3.1

- [NEW] Pet abilities pressed by the script, no autocast needed: `Pet.Growl` when a mob attacks the player instead of the pet (`petTaunt`, turn off for dungeons), `Pet.Claw` / `Pet.Bite` as pet damage. Rules for abilities the pet family lacks are skipped. Pet ability names on WoW Forever, pet bar detection without `bindings-cache.wtf`, focus via `Pet.Power` (raw focus).

## v0.3.0 (level 3)

- [NEW] Trueshot Aura (talent) kept up in `buffs`.
- [NEW] Viper Sting on targets that have mana while own mana < 70%. Serpent Sting waits while Viper Sting is on the target (one sting per hunter). `Target.ManaReal` is 0 on non-caster mobs.
- [NEW] Sniper Shot (talent) after Aimed Shot. cast time/cooldown.
- [NEW] Counterattack (talent) in melee, like Mongoose Bite only usable after a parry/dodge.
- [NEW] Aspect of the Cheetah while travelling (`useCheetah`, default OFF: Cheetah dazes when hit). Switches back to Hawk at travel end and in combat. untested `travelling` block.
- [CHANGE] Wing Clip only when the target attacks the player (`Target.TargetingMe`), saves mana while the pet tanks.
- [CHANGE] Aspect of the Hawk/Monkey in `buffs` is not cast over an active Aspect of the Cheetah (would ping-pong while travelling).

## v0.1.2

- [NEW] Elune's Light (Night Elf racial, +10% crit for 15s, 3 min CD) on elites, 2+ attackers or below 50% player HP, while the target still has more than 60% HP. Tooltip confirmed in-game.
- [CLEANUP] Removed the `#@trained` copy note from Requirements.

## v0.1.1

- [FIX] Mend Pet checks `Pet.HasBuff("Mend Pet")` instead of the player.
- [FIX] Rest: Eat/Drink only with `Player.FoodCount > 0` / `Player.WaterCount > 0`. restMana 35 to 30, restDoneMana 80 to 75.
- [FIX] Combat and pull rules wait for `not Player.IsCasting`.
- [REMOVED] Kite step `player.WalkBackward(10)` and `kiteMode`.
- [REMOVED] Racials of other races.
- [CHANGE] Level gates that only asked "is the spell learned yet" removed. Kept: Serpent Sting only up to level 9.
- [CHANGE] Aspect choice via `Player.HasSpell("Aspect of the Hawk")`.
- [CHANGE] Melee branch: Auto Attack / Raptor Strike from <= 5 yd also in `pull`.

## v0.1.0

- [NEW] Initial level-adaptive draft, built from the WoW Forever guides (Maxroll, Fextralife) and the AllGlider 2.0 action catalog.

---

© 2026 Shen Rulλng | Made for [AllGlider](https://www.allglider.com/)
