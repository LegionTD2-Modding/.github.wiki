# World

Module `proleak.world`.

The game world as live objects: players, teams, units and areas. Read-only. Main thread only.

Values are read once per frame and cached (and read again when a unit appears or dies within the
frame), so loops over many units cost one read. A
[Unit](API-World#unit) handle follows one unit: once that unit dies or a new unit takes its id, reading it
raises [UnitGone](API-Errors#unitgone).

**Classes**

- [Area](#area)
- [Unit](#unit)
- [Player](#player)
- [Team](#team-1)

**Functions**

- [players](#players-1)
- [player](#player-1)
- [teams](#teams)
- [unit](#unit-1)
- [units](#units-2)

## Area

```python
Area(name, rect, owner=None)
```

A rectangle of the map, such as a player's lane.

### contains

```python
contains(x, z)
```

True when map point `(x, z)` is inside.

### units

```python
units(**filters)
```

The units standing in this area.

## Unit

```python
Unit(unit_id, generation)
```

One unit on the map. Members read this frame's values.

### valid

False once the unit died or a new unit took its id.

### type

The unit type id, for example `peewee_unit_id`.

### kind

`fighter`, `wave_fighter`, `worker`, `king`, `mercenary`, `wave` or `other`.

### info

The [UnitInfo](API-Game-data#unitinfo) of the unit's type.

### name

Display name, for example `Peewee`.

### legion

Legion name, for example `Element` (empty for units without one).

### tier

Fighter tier.

### role

Fighter role, for example `tank` or `dps`.

### attack_type

Attack type, for example `Magic`.

### armor_type

Armor type, for example `Swift`.

### evolves_to

The unit types this unit can upgrade into.

### owner

The owning [Player](API-World#player), or None for units no player owns (wave units, kings).

### hp

Health now.

### max_hp

Maximum health.

### mana

Mana now.

### max_mana

Maximum mana.

### x

Map x position.

### z

Map z position.

### alive

True while the unit is alive.

### hidden

True for a placed fighter the game hides while its wave fighter fights.

### upgrades

Upgrade ids bought for this unit.

### researches

Research ids that apply to this unit.

### abilities

Extra abilities on the unit, such as the one a legion spell grants.

### buffs

`{buff_type: stacks}` on the unit now.

### spell

The [SpellInfo](API-Game-data#spellinfo) of the legion spell placed on this fighter, or None.

### target

The unit this one attacks, or None.

### targeted_by

The units attacking this one.

### placed

For a wave fighter, the placed fighter it fights for; else None.

### wave_fighter

For a placed fighter, the unit that fights for it during a wave; else None.

### area

The lane the unit stands in, or None.

## Player

```python
Player(slot)
```

A player in the game. Members read this frame's values.

### name

Display name.

### is_local

True for the player this client controls.

### team

The player's [Team](API-World#team).

### teammates

The other players of the team.

### attacking

The player this one sends to.

### defending

The player sending to this one.

### gold

Gold now.

### mythium

Mythium now.

### income

Income.

### workers

Worker count (fractional while one trains).

### food

Food used.

### food_cap

Food available.

### value

Fighter value.

### connected

True while connected.

### afk

True when marked away from keyboard.

### legion

The [LegionInfo](API-Game-data#legioninfo) of the chosen legion, or None.

### mastermind

The [MastermindInfo](API-Game-data#mastermindinfo) of the playstyle, or None.

### spell

The [SpellInfo](API-Game-data#spellinfo) of the chosen legion spell, or None.

### rolls

The fighters this player can build (a Mastermind roll), as UnitInfo.

### king_upgrades

`{"attack": n, "regen": n, "spell": n}` levels bought.

### lane

The player's lane as an [Area](API-World#area).

### units

```python
units(**filters)
```

The player's units.

### fighters

```python
fighters(**filters)
```

The player's placed fighters.

### workers_units

```python
workers_units()
```

The player's worker units.

### mercenaries_sent

```python
mercenaries_sent(wave=None)
```

Mercenaries this player sent, in one wave or all, as UnitInfo.

### mercenaries_received

```python
mercenaries_received(wave=None)
```

Mercenaries sent at this player, in one wave or all, as UnitInfo.

### leaked

```python
leaked(wave=None)
```

Leaked percent for a wave (the current one by default).

### selected

```python
selected()
```

The units this player has selected; empty for other players (the game keeps only yours).

## Team

```python
Team(team_id)
```

A team: its players and its king.

### players

The team's players.

### king

The team's king as a [Unit](API-World#unit), or None.

### leaked

```python
leaked(wave=None)
```

Sum of the players' leaked percent for a wave (the current one by default).

## players

```python
players()
```

Every playing player.

## player

```python
player(slot=_LOCAL)
```

The [Player](API-World#player) in `slot`, or None.

Without a slot, the player this client controls (None outside a game).

## teams

```python
teams()
```

Every team.

## unit

```python
unit(unit_id)
```

The [Unit](API-World#unit) with this id now, or None.

## units

```python
units(kind=None, type=None, name=None, legion=None, tier=None, role=None, spell=None, buff=None, attack_type=None, armor_type=None, owner=None, wave=None, near=None, where=None)
```

Every unit matching the filters.

`owner` takes a [Player](API-World#player) or a slot; `wave=True` keeps this wave's units (as `kind="wave"`);
`near=(x, z, radius)`; `where` any predicate. Name-like filters ignore case and take the
display name or the id.

---

[Previous: User interface](API-User-interface) | [Next: Events](Events)
