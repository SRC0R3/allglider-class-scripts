# Warlock - Changelog

Newest version first. The scripts contain code only, all changes are listed here.

## v1.5.6

- [CHG] Script contains code only: header and comments removed. Description, requirements, trainer list and settings are in the class notes. No rule changes.

## v1.5.5

- [CHG] Changelog moved from the script header into this file. No rule changes.

## v1.5.4

- [FIX] Real cause for no Eat/Drink: no food or water in the bags (only the empty buttons on the bar). Restored the `Refreshment` / `IsMoving` guards from v1.5.2 and added `FoodCount` / `WaterCount` checks.

## v1.5.3

- [FIX] Eat/Drink never fired in 7 rest phases (only Life Tap, then standing 60-80s). Rules simplified back to the stock form without the `Refreshment` and `IsMoving` checks to rule them out as the cause.
- [NEW] `Player.Sit` (/sit) at the end of `rest`: the character sits down while it waits instead of standing around.
- [NEW] Experimental: step out of Lightning Cloud (Kolkar Stormer, spell 6535) if it shows up as a debuff on the player (dodgeGround = true).

## v1.5.2

- [FIX] Health Funnel much stricter: player HP > 80, pet HP < 20, only one attacker, target HP > 30. The log showed 5 channels in 60s that drained the player from 89% to 65% before a 2-mob fight.
- [FIX] Rest earlier: restHealth 45 to 60, restMana 20 to 30, restDoneHealth 85 to 90. The bot chained fights without resting.
- [FIX] Combat Life Tap only above 70% HP (was 55%) and with max 1 attacker.
- [TWEAK] Drain Life from below 60% HP (was 50%). Needs to be on a bar!
- [TWEAK] Healthstone/potion at 35% (was 25%) and rate-limited with Wait(120). The stone stays in the bags on cooldown, so the inventory check alone did not stop the clicks.

## v1.5.1

- [FIX] Health Potion / Healthstone rule only fires while one is in the bags. The log showed 9 clicks every 1.5s on an empty Healthstone slot during one low-HP fight.

## v1.5.0 (level 15)

- [CHANGE] Corruption removed from level 10-45. It has a 2s cast without Improved Corruption and is not part of the Destruction leveling rotation. Level 1-9 and 46+ unchanged.
- [CHANGE] Wand finisher in level 10-45 only waits for Immolate now (Corruption check removed accordingly).
- [FIX] Conflagrate from level 25 (Destruction talent) instead of 30, and only when Immolate has less than 4s left, because Conflagrate consumes Immolate.
- [FIX] Incinerate from level 40 (Destruction talent) instead of 46.

## v1.4.3 (level 14)

- [VERSION] Switched to level-based versioning. Level 14 = v1.4.x.

## v1.3.3

- [CHANGE] Pet logic: Imp only until Summon Voidwalker is learned, then Voidwalker only (no Imp fallback when out of Soul Shards).
- [FIX] `Pet.Sacrifice` now requires Summon Voidwalker to be learned, so it can never press an Imp pet bar button.

## v1.3.2

- [FIX] `Warlock.Sacrifice` renamed to `Pet.Sacrifice`. With the class prefix the engine checks the player's spellbook and skips the pet spell.
- [FIX] Shadow Bolt pull fallback limited to level 1-5. `pull` runs more than one rule, so the unconditional fallback also fired after the curse.
- [FIX] Rest rules now also respect the `Refreshment` buff. Food/Drink alone stop protecting once their threshold is reached.
- [REMOVED] Rain of Fire and Shadowfury. OGScript cannot place ground-targeted spells.

## v1.3.1

- [FIX] AoE block now uses `Attackers` instead of `Adds`. `Adds` excludes the current target, so `Adds >= 2` only triggered at 3 mobs.
- [FIX] Panic Fear uses `Adds == 0` (single mob) instead of `Adds == 1`.
- [FIX] Life Tap and Cannibalize in `rest` no longer cancel active Food/Drink buffs.
- [FIX] Added Shadow Bolt fallback opener at the bottom of `pull` so low level characters (1-5) always have a pull action.
- [CLEANUP] Removed redundant `Target.Health <= 30` check in Bracket 6 wand condition (no behavior change).

## Older changes

- [FIX] Added `not Player.IsCasting` guards to `rest` block (Cannibalize, Eat, Drink) to prevent aborting active 10s demon summons.
- [FIX] Removed invalid `Time.Delay` from `rest` block (allowed in combat/ emergency only per OGScript validator).
- [TWEAK] Lowered Voidwalker/Imp summon mana threshold from 40% to 25% so pet recovery triggers faster between pulls.

---

© 2026 Shen Rulλng | Made for [AllGlider](https://www.allglider.com/)
