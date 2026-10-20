# Game data

Module `proleak.data`.

The game's data: units, legions, waves, mercenaries, legion spells, masterminds, king upgrades.

Values come from the game's own data tables, so they follow balance patches. Records are cached
for the session. Before the game has loaded its tables (early in the main menu) lookups return
None or empty lists.

<details>
<summary>Classes and functions (18)</summary>

**Classes**

- [UnitInfo](#unitinfo)
- [LegionInfo](#legioninfo)
- [WaveInfo](#waveinfo)
- [SpellInfo](#spellinfo)
- [MastermindInfo](#mastermindinfo)
- [KingUpgradeInfo](#kingupgradeinfo)

**Functions**

- [unit](#unit)
- [units](#units)
- [legion](#legion)
- [legions](#legions)
- [waves](#waves)
- [wave](#wave)
- [mercenaries](#mercenaries)
- [spell](#spell)
- [spells](#spells)
- [mastermind](#mastermind)
- [masterminds](#masterminds)
- [king_upgrades](#king_upgrades)

</details>

## UnitInfo

```python
UnitInfo(unit_id, raw)
```

A unit type: a fighter, a mercenary, a wave unit, a worker or a king.

### evolves_to

The units this one upgrades into (a branch has several).

### evolves_from

The units that upgrade into this one.

## LegionInfo

```python
LegionInfo(legion_id, raw)
```

A legion (Element, Grove, ... Mastermind).

### fighters

```python
fighters()
```

Every fighter of this legion, base units and upgrades.

## WaveInfo

```python
WaveInfo(raw)
```

One of the waves: its number, name, unit type and count.

## SpellInfo

```python
SpellInfo(spell_id, raw)
```

A legion spell. `targets_fighter` is True for spells put on one fighter.

## MastermindInfo

```python
MastermindInfo(mastermind_id, raw)
```

A Mastermind playstyle (Lock-In, Greed, Redraw, ...).

## KingUpgradeInfo

```python
KingUpgradeInfo(short_id, research_id, raw)
```

One of the three king upgrades: `attack`, `regen` or `spell`.

## unit

```python
unit(unit_type)
```

The [UnitInfo](API-Game-data#unitinfo) of `unit_type` (an id such as `peewee_unit_id`), or None.

## units

```python
units(kind=None, name=None, legion=None, tier=None, role=None, attack_type=None, armor_type=None, where=None)
```

Every unit type matching the filters. `legion` takes a legion id or name.

## legion

```python
legion(legion_id)
```

A [LegionInfo](API-Game-data#legioninfo) by id or name, or None.

## legions

```python
legions()
```

Every legion.

## waves

```python
waves()
```

Every wave, by number (the tables' template row, level 0, is left out).

## wave

```python
wave(number)
```

The [WaveInfo](API-Game-data#waveinfo) of wave `number`, or None.

## mercenaries

```python
mercenaries()
```

Every mercenary a player can send, cheapest first.

## spell

```python
spell(spell_id)
```

A [SpellInfo](API-Game-data#spellinfo) by id or name, or None.

## spells

```python
spells()
```

Every legion spell.

## mastermind

```python
mastermind(mastermind_id)
```

A [MastermindInfo](API-Game-data#mastermindinfo) by id or name, or None.

## masterminds

```python
masterminds()
```

Every Mastermind playstyle.

## king_upgrades

```python
king_upgrades()
```

The three king upgrades.

---

[Previous: Errors](API-Errors) | [Next: Game modes](API-Game-modes)
