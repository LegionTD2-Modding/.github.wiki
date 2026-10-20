# Game state

Module `proleak.game`.

Read-only view of the game: players and units. Main thread only.

**Contents**

- [local_player](#local_player)
- [unit](#unit)
- [units](#units)
- [version](#version)
- [built_for](#built_for)
- [available](#available)

## local_player

```python
local_player()
```

The player slot you control (1 to 8).

## unit

```python
unit(unit_id)
```

`{id, type, owner, x, z, alive, placed, wave_fighter}` for a unit id, or None.

In a wave a placed fighter sends a separate unit to fight: `wave_fighter` is that unit for a
placed fighter and `placed` is the placed fighter for a wave fighter; both are -1 otherwise.

## units

```python
units()
```

Every unit on the map, as [unit](API-Game-state#unit) dicts.

## version

```python
version()
```

The running game's version (`gameversion.txt`), such as `26.10a`.

## built_for

```python
built_for()
```

The game version this ProLeak was built for.

## available

```python
available(name)
```

True when an event, an action (`actions.hire`) or a ProLeak feature (`world`) runs on this game.

Otherwise the reason, as a string: what it depends on changed in the game, or is missing.
The player can run a changed one anyway from Mods > Advanced > Game version.

---

[Previous: Errors](API-Errors) | [Next: Mouse and keyboard](API-Mouse-and-keyboard)
