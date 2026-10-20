# Game modes

Module `proleak.modes`.

Game modes: your own rules on ProLeak's local server.

A mode runs in two places. Its client-scope code is the rest of your plugin (`proleak.on`,
`ui`, ...). Its server scope is the code this module calls: the `setup` given to `mode`, the
handlers given to `on`, and the policies and timers they set. Only server-scope code of the mode
the server runs reaches the server; anything else raises `NotAllowedHere`.

Server scope must be deterministic: use `game.random` and the server clock (`game.tick`,
`game.after`, `game.every`), never `random` or `time`, so a game replays the same.

<details>
<summary>Classes and functions (13)</summary>

**Classes**

- [bots](#bots)
- [Lane](#lane)
- [Player](#player)
- [Unit](#unit)
- [System](#system)
- [Gate](#gate)
- [Game](#game-1)
- [ServerEvent](#serverevent)

**Functions**

- [mode](#mode)
- [on](#on)
- [play](#play)
- [list_modes](#list_modes)
- [game](#game)

</details>

## mode

```python
mode(name, *, title, description, image=None, map='legiontd2', players=None)
```

Registers a game mode of this plugin; decorates its `setup(game)`.

`setup` runs on the server once, before the first client connects: it sets the lanes, switches
systems off and replaces policies. The mode gets a card on the More game modes screen with its
`title`, its `description` and its `image` (a PNG or JPG in the plugin's folder, at most 2 MB;
the game's custom game picture when none is given). `play(name)` starts it from code.
`players` is the players a side the mode is made for.

## on

```python
on(event, pre=False, priority=0)
```

Subscribes a server-scope handler, called while this plugin's mode runs.

`ev` is a server event: its units are server units (`Unit`), its players `Player`, and
`ev.game` is the game. `pre=True` handlers may change editable fields or cancel.

## play

```python
play(name)
```

Starts a local game with this plugin's mode `name`; raises `ModeError` with the reason.

## list_modes

```python
list_modes()
```

Every mode: the default game first, then each plugin's, as dicts (id, owner, name, title, map, players).

## game

```python
game()
```

The running mode's game (server scope only).

## bots

The bots a mode seats on its lanes.

### basic

```python
basic(king_heal=0.0)
```

ProLeak's basic bot: it picks a legion, builds for the next wave, buys workers, sends with
Auto Income (Auto Power once a teammate sends) and heals its king with King Regen after a
wave took more than `king_heal` (a share, 0 to 1) of its life.

## Lane

```python
Lane(raw)
```

One lane, set during setup: who holds it.

### kind

"human", "bot", "idle" or "closed".

### human

```python
human()
```

### bot

```python
bot(ai)
```

### idle

```python
idle()
```

The lane plays: its waves come, nobody builds.

### closed

```python
closed()
```

## Player

```python
Player(raw)
```

A player by slot. Setting a resource shows it at once.

## Unit

```python
Unit(raw)
```

A server unit by id.

### controlled

True: the mode drives it, it follows only the mode's orders.

### order_move

```python
order_move(x, z)
```

### order_attack

```python
order_attack(target)
```

Attack `target`, even one this unit ignores (the order lifts the ignore).

### ignore

```python
ignore(target)
```

Never take `target` as a target, and drop it at once if attacking it.

The unit picks another target or walks on. A later unit given `target`'s id is not
ignored.

### unignore

```python
unignore(target)
```

Let the unit take `target` as a target again.

### kill

```python
kill()
```

It dies at once; nobody earns its bounty.

## System

```python
System(game, name)
```

One system of the server: `enabled`, and its policies as attributes.

## Gate

```python
Gate(raw)
```

A side's corridor gate (the 2v2 map has one each side).

### open

```python
open()
```

Opens it now: the units it held go on.

### close

```python
close()
```

### life

None, or the life of a closed gate the waiting wave must break: it opens when the life is gone.

## Game

```python
Game(raw)
```

The server-side game of the running mode.

### lanes

`game.lanes[slot]`, slots 1 to 8 (set them in setup).

### units

```python
units(owner=None, lane=None, type=None)
```

The units alive, those of an owner slot, a lane or a unit type when given.

### gate

```python
gate(side)
```

The `"west"` or `"east"` corridor gate.

### unit

```python
unit(id)
```

### tick

The server clock, in milliseconds.

### random

```python
random(n)
```

A number from 0 to n - 1 from the game's own seeded stream.

### random_float

```python
random_float()
```

### after

```python
after(ms, fn)
```

Runs fn() once, ms from now on the server clock; returns the timer.

### every

```python
every(ms, fn)
```

Runs fn() every ms until cancelled or the game ends; returns the timer.

### cancel

```python
cancel(timer)
```

### spawn

```python
spawn(type, owner, x, z)
```

A new unit of `type` for the `owner` slot at (x, z); it stands until ordered.

## ServerEvent

A server event: its units are server units, its players `Player`, and `ev.game` the game.

---

[Previous: Game data](API-Game-data) | [Next: Game state](API-Game-state)
