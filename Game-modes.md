# Game modes

A game mode is a plugin's own rules for ProLeak's local server. The mode sets who holds each
lane, switches whole systems of the game off, replaces single rules (policies), reacts to what
happens on the server, and drives the game through a server-side `game` object. Everything
it does not change plays as the official game.

Modes run on the local server only, which needs `dev: true` in `proleak.yml` while it is being
built.

**Contents**

- [A first mode](#a-first-mode)
- [Client scope and server scope](#client-scope-and-server-scope)
- [Lanes](#lanes)
- [Systems](#systems)
- [Policies](#policies)
- [Server events](#server-events)
- [The game](#the-game)
- [Corridor gates](#corridor-gates)
- [Determinism](#determinism)
- [Budgets and faults](#budgets-and-faults)

## A first mode

```python
from proleak import modes

@modes.mode("half", title="Half damage", description="Every hit does half its damage.")
def setup(game):
    """Runs on the server once, before the player joins."""
    game.lanes[1].human()
    game.lanes[2].bot(modes.bots.basic())
    game.lanes[5].idle()
    game.lanes[6].idle()
    game.mercenaries.enabled = False
    game.waves.build_seconds = lambda wave, seconds: 20

@modes.on("unit.damaged", pre=True)
def halve(ev):
    ev.damage *= 0.5

@modes.on("wave.ended")
def bonus(ev):
    for player in ev.game.players:
        player.gold += 10
```

The PROLEAK MODES screen of the main menu shows each mode as a card: its `title`, its
`description` and its `image` (`modes.mode(..., image="art/card.png")`: a PNG or JPG in the
plugin's folder, at most 2 MB; without one the card shows the game's custom game picture).
`modes.play("half")` starts it from the plugin's own code; it raises `ModeError` with the
reason when the game cannot start.

## Client scope and server scope

A mode plugin runs code in two places of the same game process:

- **Client scope** is the rest of the plugin: `proleak.on`, `ui`, `camera`, `actions` and the
  others, under the [rules](Server-rules) of a local server. It changes what this player sees and
  sends.
- **Server scope** is the code ProLeak calls for the mode: the `setup` given to `modes.mode`,
  the handlers given to `modes.on`, and the policies and timers they set. It changes the game
  itself.

Only the server scope of the mode the server is playing reaches the server. A call from client
scope, from another plugin, or with no mode playing raises `NotAllowedHere`. Server handlers
receive server units and players, never the client's `world` objects.

## Lanes

In `setup`, `game.lanes[slot]` (slots 1 to 8; 1 to 4 are the west team) takes one of:

| Call | The lane |
|---|---|
| `human()` | the player at this computer (slot 1) |
| `bot(modes.bots.basic())` | ProLeak's bot (see below) |
| `idle()` | plays: its waves come and nobody builds |
| `closed()` | is no lane at all |

A team with nobody on it has no king. The lanes are fixed once the game starts.

ProLeak's basic bot is the Mastermind with one of fourteen playstyles at random. It keeps the
six fighters of its offer that the game's autopicker scores best (a Yolo or Chaos bot plays
its own draw) and shows the whole offer in its team's chat a few seconds later. It is paid its
playstyle's gold and income. At the start of each build phase it places the
fighters that suit the next wave best (their attack against the wave's armour, over the wave's
attack against theirs) until its value reaches 92.5% of the wave's recommended value (95% from
wave 10) plus what its attacker can send; it upgrades
instead when an upgrade is worth more per gold, and buys workers with what is left. Its fighters
stand in a block a quarter of the lane back from the front, in staggered rows so each can touch
six others, with some on the far left and far right to split the wave. It sends with Auto Income, and with Auto Power for the rest of the game once
a teammate sends by hand or chooses Auto Power. After a wave that hurt its king it buys King
Regen before the next one, unless a teammate plans to send (Auto Power, a "wants to hire"
signal, or mercenaries hired this phase worth half the mythium held when it began).
`modes.bots.basic(king_heal=0.2)` heals only after a wave took more than a fifth of the king's
life (0, the default: any damage).

## Systems

Each system has a switch, `game.<system>.enabled`, on by default. A switch can change at any
time from server scope.

| System | Switched off |
|---|---|
| `economy` | no income, no bounty, no mythium gathered |
| `building` | placing and upgrading fighters are refused |
| `waves` | no wave comes; each build phase ends as if its wave were cleared |
| `movement` | units stand where they are |
| `combat` | nobody attacks |
| `mercenaries` | hiring is refused |
| `spells` | no legion spell is offered |
| `notices` | no banners, pings or music |
| `bots` | bots do nothing |
| `gates` | no corridor gate is placed (2v2 map): the waves walk straight to their king |

## Policies

A policy is one decision of the server, replaced by a function:
`game.combat.damage = fn`. A policy that returns `None` lets the server decide as the official
game does, so it can change only the cases it cares about. Setting a policy to `None` restores
the official rule. Units are server units, players `Player`.

| System | Policy | Arguments | Answer |
|---|---|---|---|
| economy | `income` | player, the income it would pay | the gold paid when a wave is cleared |
| economy | `bounty` | dead unit, killer, the bounty | the gold the kill pays |
| economy | `mythium_rate` | player, its gather rate | the workers' rate (1 is the game's) |
| building | `can_build` | player, unit type, x, z | whether it may be placed there (`True` lifts the lane and grid rules) |
| building | `cost` | player, unit type, its gold cost | what placing it costs |
| waves | `units` | wave, lane | the unit types that come down the lane, in order |
| waves | `build_seconds` | wave, its build seconds | the build phase before it |
| waves | `next_wave` | the wave cleared, the next one | the next wave; 0 ends the game, won by the player |
| movement | `route` | unit | the points it walks instead of its lane's route |
| combat | `damage` | attacker, target, the damage | the damage dealt |
| combat | `target` | unit, the units it could attack | the one it attacks |
| mercenaries | `stock` | player, mercenary type, its stock | how many can be hired now |
| mercenaries | `delivery` | player, the lane it would go to | the lane a mercenary goes to |
| spells | `offer` | player, the legion spells offered | the ones offered instead |
| gates | `holds` | unit | whether a gate waits for it and sends it on when it opens (default: every wave unit the mode neither controls nor routes) |
| gates | `opens` | side (`west`, `east`), the units the gate waits for | whether it opens now (default: once they are all through the corridor top) |

A wave number or lane a policy names that the game does not have stops the mode.

## Server events

`modes.on(event, pre=False, priority=0)` subscribes a server handler. `ev.game` is the game.
Pre handlers may change the editable fields or cancel.

| Event | Fields | Pre |
|---|---|---|
| `game.started` | | |
| `game.ended` | `won_side` (`west`, `east`), `reason` | |
| `game.tick` | `tick`, the server clock in milliseconds | |
| `wave.started` | `wave` | |
| `wave.ended` | `wave` | |
| `unit.spawned` | `unit`, `type`, `owner`, `lane` | |
| `unit.died` | `unit`, `killer` | |
| `unit.damaged` | `unit`, `source`, `damage` (editable) | yes, cancellable |
| `unit.attacking` | `unit`, `target`; raised when a unit takes a new target | yes, cancellable |
| `player.income` | `player`, `amount` (editable) | yes |
| `lane.leaked` | `lane`, `wave`; once a wave, when the lane's fighters have all fallen | |
| `gate.opened` | `side`, `reason` (`wave`, `mode` or `broken`) | |

`game.tick` and `unit.damaged` are raised only while a handler is subscribed.

## The game

| Member | |
|---|---|
| `game.lanes[slot]` | the lanes, set in `setup` |
| `game.players` | each lane's player: `slot`, `gold`, `mythium`, `income`, `workers` (settable, shown at once), `value` |
| `game.units(owner=, lane=, type=)` | the units alive, filtered |
| `game.unit(id)` | one unit |
| `game.wave`, `game.tick` | the wave, the server clock in milliseconds |
| `game.random(n)`, `game.random_float()` | the game's own seeded stream |
| `game.after(ms, fn)`, `game.every(ms, fn)`, `game.cancel(timer)` | timers on the server clock; none runs after the game ends |
| `game.spawn(type, owner, x, z)` | a new unit, which stands until ordered |
| `game.gate(side)` | a corridor gate, `west` or `east` (see below) |

A unit has `id`, `type`, `owner`, `lane`, `x`, `z`, `alive`, `life` (settable), and:

- `controlled = True`: the mode drives it; it stops, leaves its route and attacks only what it
  is ordered to.
- `order_move(x, z)`, `order_attack(unit)`.
- `kill()`: it dies at once and nobody earns its bounty.

## Corridor gates

On the 2v2 map each side's wave waits behind a gate at the bottom of its corridor; by default
the gate opens once the wave is through the corridor top, and closes again when the next wave
has come. A mode changes this with the `gates` system and its policies, or drives a gate
directly:

- `gate.is_open`, `gate.open()`, `gate.close()`.
- `gate.life = 500` on a closed gate: the gate becomes a target of the wave waiting behind it
  (armoured, without an attack) and opens when its life is gone. A gate with a life ignores the
  default opening; the `opens` policy and `gate.open()` still open it.

```python
@modes.on("wave.started")
def sturdy_gates(ev):
    for side in ("west", "east"):
        ev.game.gate(side).life = 400
```

## Determinism

Watching a recording of a mode game is exact whatever the mode's code does: the recording holds
every message the server sent, and playback sends them again as they were. Each local game also
has its own seed, made from its mode, its players and its start time, and every random draw of
the server (combat, bots, sends, `game.random`) comes from it; the recording names the seed, the
mode and the version of its plugin.

Determinism matters when a game is played again from its commands, by running the server again
(to take over a recording partway, for example). For that, a mode's code must give the same result
for the same game: use `game.random`, `game.after`, `game.every` and `game.tick`. The `random` and
`time` modules give another result on each run.

## Budgets and faults

Each handler, policy and timer has the plugin's handler budget (50 ms by default), and all of a
mode's server code shares 20 ms in each server tick. A mode that raises, runs past either
budget, or loses its plugin (turned off or reloaded) stops: the game ends at once with the
reason across the screen.

---

[Previous: Chat, camera, input and more](Chat-camera-input-and-more) | [Next: Game updates](Game-updates)
