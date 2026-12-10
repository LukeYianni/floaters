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

- Each round, every combatant declares **two actions**. Enemies get **one** (provisional).
- **Each move has a fixed initiative (1–6).** Declaring the move fixes its slot. There is no "act at that number or lower".
- Declarations are made and revealed **simultaneously and openly**, enemies included.
- Resolution goes **1 first, 6 last**.
- Declared actions are not cancelled or retimed by other actions. Modifying numbers or stopping an action should be **rare**, because having a declared action cancelled feels bad (like being stunned every round).
- Timing matters through fiction and position instead: a gun used in melee range might shoot at disadvantage, and killing someone before their slot stops their action.
- **Ties: the crew goes first.**
- Actions that need no roll (moving, drawing a weapon) just happen.
- Combat only, for now.

### The core tradeoff

The decision each round is "do I do the lighter thing early, or the more impactful thing late?" Moving to a terminal and interacting with it might be a low-initiative turn and nothing else. Someone firing a rocket launcher acts at the end of the round.

Weapons give characters identity: a gun fires on 4, a sword strikes on 3. A melee specialist wants to close the distance and strike before the gunner shoots. Movement is on 2 for everyone, so closing in becomes a cat-and-mouse exchange. That is accepted as fine.

An obvious best combo (e.g. move on 2, shoot on 4 every round) is **also accepted**. Nothing stops it, and the interplay with enemies is what matters.

### Superseded

The earlier version let you act at your declared number **or lower**, and was dropped. It made high numbers a safe default (more flexibility for only a speed cost), and so made low numbers pointless.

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

## Ship Combat (early idea)

The initiative system should extend to ship combat. Nothing here is decided.

- **Modules hold the move lists.** Each ship module has its own available moves, each with a fixed initiative, like weapons do for personal combat. Examples: the gunning bay fires or reloads, the cockpit handles evading, chasing and other distance-based moves, and engineering reroutes power, repairs or overdrives.
- **One ship move per round.** A character takes **one ship move and one personal action** if they want it. A character can fire the ship's gun and still go fight boarders.
- **Customisation.** The ship's layout, modules, crew and drones determine what the crew can do and how fast. This works like picking a gun for personal combat. Upgrades could buy speed, e.g. a cheap drone reloads on 6 while a skilled crew member does it on 4.
- **Empty stations.** Which modules go unused depends on the ship's layout, crew and drones.
- **Players track it.** The players control and divide up crew members and AI or drones across modules. The GM does not track them. This also keeps GM bookkeeping low.
- Related: `mechanics/drones.md`.

### Range

Distance between ships uses **simple range bands** (e.g. close, medium, far), not a map. The pilot's moves (chase, evade) shift the range. Weapons would have a preferred band.

### Module damage

- Hits land on **individual modules**, not on the ship as a whole.
- Each module has a **damage track**, not a couple of boxes. At certain marks on the track something happens, such as a table to roll on when the engineering bay has taken 2 damage.
- Results are escalating trouble, like a fire breaking out, before the module goes fully offline.
- Complications are decided case by case. They do not have to pull crew away from their stations. They just need to pose a threat.

### Hazards as initiative actors

Hazards sit on the initiative track like enemies do. Example: a fire gets a number, and every round on that number it deals extra damage to the bay and everyone in that room. The crew can see how long they have to put it out or get out. The same system handles enemies and hazards.

### Ship combat questions

- **Contested moves.** If two pilots both act on 2, one chasing and one evading, is that a contested roll or do they cancel? Undecided. One idea is the player pilot rolls against the enemy ship's handling, so the GM still doesn't roll.
- **Who rolls for enemies.** See the open question below. It affects ship combat the same way.
- How do drones and NPC crew compare to PCs in speed, and can they be upgraded?
- Do ships have fixed or chosen initiatives per move, like weapons?

## Open Questions

- **Do enemies roll?** Fixed enemy slots pull towards enemies acting on their own, which normally means a roll. Enemies shouldn't get to do things for free. One option keeps the dice with the players: when an enemy shoots on 4, the targeted player rolls to defend, so the GM still never rolls. Undecided. Check whether Doom Song has GMs roll.
- **GM moves vs slots.** `rolling.md` says the GM never rolls and enemies act through GM moves on a 1–3. This system may replace GM moves in combat.
  - *Option 1:* enemies only act in their slot. A failed PC roll costs the PC something but gives no free GM move. Cleaner, and leaning this way.
  - *Option 2:* both exist. More PbtA, but a PC can be hit twice for one failure.
  - Needs a look at how Doom Song handles failure. If Option 1, enemy moves in `enemies.md` need an initiative each.
- **Edge details.**
  - *Timing:* before or after reveal? After is much stronger and a real decision. Leaning after.
  - *Size:* ±1 per Edge spent?
  - *Direction:* can it move enemy numbers, not just your own? Would need a fiction trigger and a limit.
- **Enemy numbers.** One per enemy for now. Squads and hordes could act as a single entity on a single number. Bosses might get two. Unsure.
- **Shared slots.** If a swordsman and a gunner both move on 2, do the moves happen at once, or does crew-first mean the enemy can always step away after the PC closes in? This affects who wins a chase. Check how Doom Song handles it. Otherwise leave it for playtesting.
- **Pre-empting later actions.** What can a 2 or 3 do to a 6? Current answer: fiction and position (disadvantage, kills), not cancellation. Not yet worked through.
- **Targets gone.** What happens to a slow action whose target is already dead or gone by its slot?
- **Edge, revisited.** The Edge idea (shifting a number by ±1) assumed numbers were chosen. With fixed move initiative it needs rethinking, e.g. as a way to change a move's slot for one round.
- **Same number twice.** Can a combatant declare two actions at the same initiative?
- **Slot contents.** Where do Fight, Hunt, Defend, and the weapon moves sit? How do weapon Load and Ammo fit?
- **Defend.** Holds currently last until you press the attack or the threat resolves. Need to define how that works across rounds.
- **Entering and leaving.** What starts and ends round-based play, given the game is fiction-first?
- **Bookkeeping.** Check that four PCs plus enemies across six slots stays light (principle 6).
- **Interrupts.** What happens when someone is hit before their slot comes up?

## Design-Principle Checks

- *Action over planning:* choosing two numbers is a small amount of planning. It stays fine if it is fast.
- *Minimal bookkeeping:* watch the number of enemies tracked per round.
- *Fiction-first:* slots must not turn combat into "do my thing on my number". Rolls and consequences should still follow the fiction.
