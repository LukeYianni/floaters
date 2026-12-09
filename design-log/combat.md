---
status: open
tags: [design-log, combat, initiative, turn-order]
related: [mechanics/rolling.md, mechanics/enemies.md, mechanics/weapons.md, core-mechanics.md]
---

# Combat and Turn Order — Design Log

Inspired by *Doom Song*. Nothing here is in a mechanics file yet. Doom Song's actual rules still need to be checked.

## Goal

Combat that is quick and simple but gives players a real decision each round, slightly crunchy. The decision is about **what kind of action you take**, not raw power.

## Current Direction

- Each round, every combatant declares **two initiative numbers (1–6)**. Enemies get **one** (provisional).
- Numbers are declared and revealed **simultaneously and openly**, enemies included.
- Resolution goes **1 first, 6 last**.
- When your number comes up you may take **any action at that number or lower**. You can change your mind from what you had planned.
- **Ties: the crew goes first.**
- Actions that need no roll (moving, drawing a weapon) just happen.
- Combat only, for now.

### The core tradeoff

Higher numbers are strictly more flexible and cost only speed. Low numbers act first but are limited to a narrow set of actions. The decision each round is commitment and speed against flexibility. This only works if the fast slots are worth wanting, which depends on what lives in each slot.

### Initiative is an action category, not a power level

Slots group kinds of action. Initiative does not scale damage. First-pass sketch, **not decided**:

| # | Type | Examples |
|---|---|---|
| 1 | Readying | draw/stow weapon, raise shield, take cover, brace |
| 2 | Movement | reposition, close/break distance |
| 3 | Quick strike | melee attack, snap shot, throw, quick hack of an object |
| 4 | Committed action | aimed shot, Defend, create an advantage, drone orders |
| 5 | Technical | Hack, Fix, Study, first aid |
| 6 | Heavy | reload, heavy weapon, Break, big weapon moves |

### Statuses

Statuses can shift numbers (e.g. a debilitated enemy acts 1 later). Not listing them yet.

### Edge

Edge can change numbers slightly. This gives Edge a use beyond +1d.

## Open Questions

- **GM moves vs slots.** `rolling.md` says the GM never rolls and enemies act through GM moves on a 1–3. This system may replace GM moves in combat.
  - *Option 1:* enemies only act in their slot. A failed PC roll costs the PC something but gives no free GM move. Cleaner, and leaning this way.
  - *Option 2:* both exist. More PbtA, but a PC can be hit twice for one failure.
  - Needs a look at how Doom Song handles failure. If Option 1, enemy moves in `enemies.md` need an initiative each.
- **Edge details.**
  - *Timing:* before or after reveal? After is much stronger and a real decision. Leaning after.
  - *Size:* ±1 per Edge spent?
  - *Direction:* can it move enemy numbers, not just your own? Would need a fiction trigger and a limit.
- **Enemy numbers.** One per enemy for now. Squads and hordes could act as a single entity on a single number. Bosses might get two. Unsure.
- **Same number twice.** Can a combatant declare the same number for both actions?
- **Slot contents.** Where do Fight, Hunt, Defend, and the weapon moves sit? How do weapon Load and Ammo fit?
- **Defend.** Holds currently last until you press the attack or the threat resolves. Need to define how that works across rounds.
- **Entering and leaving.** What starts and ends round-based play, given the game is fiction-first?
- **Bookkeeping.** Check that four PCs plus enemies across six slots stays light (principle 6).
- **Interrupts.** What happens when someone is hit before their slot comes up?

## Design-Principle Checks

- *Action over planning:* choosing two numbers is a small amount of planning. It stays fine if it is fast.
- *Minimal bookkeeping:* watch the number of enemies tracked per round.
- *Fiction-first:* slots must not turn combat into "do my thing on my number". Rolls and consequences should still follow the fiction.
