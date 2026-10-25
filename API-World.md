# World

```python
from proleak import world
```

The game world as live objects: players, teams, units and areas. Read-only. Main thread only.

## Classes

| Class | Description |
|---|---|
| <code><a href="#area-class"><b>Area</b></a></code> | A rectangle of the map, such as a player's lane. |
| <code><a href="#unit-class"><b>Unit</b></a></code> | One unit on the map. |
| <code><a href="#player-class"><b>Player</b></a></code> | A player in the game. |
| <code><a href="#team-class"><b>Team</b></a></code> | A team: its players and its king. |

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#players"><b>players</b></a>()</code> | <code>list[<a href="#player-class">Player</a>]</code> | Every playing player. |
| <code><a href="#player"><b>player</b></a>(slot: int &#124; None = ...)</code> | <code><a href="#player-class">Player</a> &#124; None</code> | The [Player](API-World#player-class) in `slot`, or None. |
| <code><a href="#teams"><b>teams</b></a>()</code> | <code>list[<a href="#team-class">Team</a>]</code> | Every team. |
| <code><a href="#unit"><b>unit</b></a>(unit_id: int)</code> | <code><a href="#unit-class">Unit</a> &#124; None</code> | The [Unit](API-World#unit-class) with this id now, or None. |
| <code><a href="#units"><b>units</b></a>(kind: str &#124; None = None, type: str &#124; None = None, name: str &#124; None = None, legion: str &#124; None = None, tier: int &#124; None = None, role: str &#124; None = None, spell: str &#124; None = None, buff: str &#124; None = None, attack_type: str &#124; None = None, armor_type: str &#124; None = None, owner: <a href="#player-class">Player</a> &#124; int &#124; None = None, wave: bool &#124; None = None, near: tuple[float, float, float] &#124; None = None, where: Callable[[<a href="#unit-class">Unit</a>], bool] &#124; None = None)</code> | <code>list[<a href="#unit-class">Unit</a>]</code> | Every unit matching each filter given; a filter left None matches every unit. |

## Values

| Value | Type | Description |
|---|---|---|
| <code><a href="#wave"><b>wave</b></a></code> <sub>read-only</sub> | <code>int</code> | The wave being played or built for; 0 outside a game. |
| <code><a href="#phase"><b>phase</b></a></code> <sub>read-only</sub> | <code>str</code> | `"build"` or `"fight"`; `"none"` outside a game. |
| <code><a href="#wave_info"><b>wave_info</b></a></code> <sub>read-only</sub> | <code><a href="API-Game-data#waveinfo-class">WaveInfo</a> &#124; None</code> | The [WaveInfo](API-Game-data#waveinfo-class) of `wave`, or None. |

## Detailed description

Values are read once per frame and cached (and read again when a unit appears or dies within the
frame), so loops over many units cost one read. A
[Unit](API-World#unit-class) handle follows one unit: once that unit dies or a new unit takes its id, reading it
raises [UnitGone](API-Errors#unitgone-class).

## Function documentation

<a id="players"></a>

<div class="api-signature" markdown="1">

```python
# Every playing player.
def players() -> list[Player]
```

</div>

<a id="player"></a>

<div class="api-signature" markdown="1">

```python
# The Player in slot, or None.
def player(slot: int | None = ...) -> Player | None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

Without a slot, the player this client controls (None outside a game).

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>slot</code> | <code>int &#124; None</code> | <code>...</code> | The player's slot, 1 to 8. Left out: the player this client controls. |

</details>

<a id="teams"></a>

<div class="api-signature" markdown="1">

```python
# Every team.
def teams() -> list[Team]
```

</div>

<a id="unit"></a>

<div class="api-signature" markdown="1">

```python
# The Unit with this id now, or None.
def unit(unit_id: int) -> Unit | None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit_id</code> | <code>int</code> | required | The unit's id. |

</details>

<a id="units"></a>

<div class="api-signature" markdown="1">

```python
# Every unit matching each filter given; a filter left None matches every
# unit.
def units(
    kind: str | None = None,
    type: str | None = None,
    name: str | None = None,
    legion: str | None = None,
    tier: int | None = None,
    role: str | None = None,
    spell: str | None = None,
    buff: str | None = None,
    attack_type: str | None = None,
    armor_type: str | None = None,
    owner: Player | int | None = None,
    wave: bool | None = None,
    near: tuple[float, float, float] | None = None,
    where: Callable[[Unit], bool] | None = None,
) -> list[Unit]
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>kind</code> | <code>str &#124; None</code> | <code>None</code> | The unit's [kind](API-World#unit-kind): `fighter`, `wave_fighter`, `worker`, `king`, `mercenary`, `wave` or `other`. |
| <code>type</code> | <code>str &#124; None</code> | <code>None</code> | The unit type id, such as `peewee_unit_id`, ignoring case. |
| <code>name</code> | <code>str &#124; None</code> | <code>None</code> | The unit's display name or its type id, ignoring case. |
| <code>legion</code> | <code>str &#124; None</code> | <code>None</code> | Its legion's id or name, ignoring case. |
| <code>tier</code> | <code>int &#124; None</code> | <code>None</code> | Its tier, 1 to 6. |
| <code>role</code> | <code>str &#124; None</code> | <code>None</code> | The game's `inforole`, ignoring case. |
| <code>spell</code> | <code>str &#124; None</code> | <code>None</code> | The legion spell on it, by id or name. |
| <code>buff</code> | <code>str &#124; None</code> | <code>None</code> | A buff id it carries now. |
| <code>attack_type</code> | <code>str &#124; None</code> | <code>None</code> | Its attack type, such as `atk_pierce`, ignoring case. |
| <code>armor_type</code> | <code>str &#124; None</code> | <code>None</code> | Its armor type, such as `arm_fortified`, ignoring case. |
| <code>owner</code> | <code><a href="#player-class">Player</a> &#124; int &#124; None</code> | <code>None</code> | The owner, as a [Player](API-World#player-class) or a slot. |
| <code>wave</code> | <code>bool &#124; None</code> | <code>None</code> | True keeps the wave's creatures only, as `kind="wave"` does. |
| <code>near</code> | <code>tuple[float, float, float] &#124; None</code> | <code>None</code> | <code>(x,&nbsp;z,&nbsp;radius)</code>: keeps the units within `radius` of map point <code>(x,&nbsp;z)</code>. |
| <code>where</code> | <code>Callable[[<a href="#unit-class">Unit</a>], bool] &#124; None</code> | <code>None</code> | Called with each unit the other filters kept; keeps those it returns True for. |

</details>

## Value documentation

<a id="wave"></a>

<div class="api-signature" markdown="1">

```python
# The wave being played or built for; 0 outside a game.
wave: int  # read-only
```

</div>

<a id="phase"></a>

<div class="api-signature" markdown="1">

```python
# "build" or "fight"; "none" outside a game.
phase: str  # read-only
```

</div>

<a id="wave_info"></a>

<div class="api-signature" markdown="1">

```python
# The WaveInfo of wave, or None.
wave_info: WaveInfo | None  # read-only
```

</div>

<a id="area-class"></a>

<div class="api-signature" markdown="1">

```python
# A rectangle of the map, such as a player's lane.
class Area
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#area-name"><b>name</b></a></code> | <code>str</code> | Its name, such as <code>lane&nbsp;1</code>. |
| <code><a href="#area-owner"><b>owner</b></a></code> | <code><a href="#player-class">Player</a> &#124; None</code> | The player it belongs to, or None. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#area-contains"><b>contains</b></a>(x: float, z: float)</code> | <code>bool</code> | True when map point <code>(x,&nbsp;z)</code> is inside. |
| <code><a href="#area-units"><b>units</b></a>(**filters)</code> | <code>list[<a href="#unit-class">Unit</a>]</code> | The units standing in this area. |

### Property documentation

<a id="area-name"></a>

<div class="api-signature" markdown="1">

```python
# Its name, such as lane 1.
name: str
```

</div>

<a id="area-owner"></a>

<div class="api-signature" markdown="1">

```python
# The player it belongs to, or None.
owner: Player | None
```

</div>

### Method documentation

<a id="area-contains"></a>

<div class="api-signature" markdown="1">

```python
# True when map point (x, z) is inside.
def contains(x: float, z: float) -> bool
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |

</details>

<a id="area-units"></a>

<div class="api-signature" markdown="1">

```python
# The units standing in this area.
def units(**filters) -> list[Unit]
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>**filters</code> |  | any keywords | Any filters of [units](API-World#units), as keywords. |

</details>

<a id="unit-class"></a>

<div class="api-signature" markdown="1">

```python
# One unit on the map. Members read this frame's values.
class Unit
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#unit-id"><b>id</b></a></code> | <code>int</code> | Its id; a new unit may take it once this one is gone. |
| <code><a href="#unit-valid"><b>valid</b></a></code> <sub>read-only</sub> | <code>bool</code> | False once the unit died or a new unit took its id. |
| <code><a href="#unit-type"><b>type</b></a></code> <sub>read-only</sub> | <code>str</code> | The unit type id, for example `peewee_unit_id`. |
| <code><a href="#unit-kind"><b>kind</b></a></code> <sub>read-only</sub> | <code>str</code> | `fighter`, `wave_fighter`, `worker`, `king`, `mercenary`, `wave` or `other`. |
| <code><a href="#unit-info"><b>info</b></a></code> <sub>read-only</sub> | <code><a href="API-Game-data#unitinfo-class">UnitInfo</a> &#124; None</code> | The [UnitInfo](API-Game-data#unitinfo-class) of the unit's type. |
| <code><a href="#unit-name"><b>name</b></a></code> <sub>read-only</sub> | <code>str</code> | Display name, for example `Peewee`. |
| <code><a href="#unit-legion"><b>legion</b></a></code> <sub>read-only</sub> | <code>str</code> | Legion name, for example `Element` (empty for units without one). |
| <code><a href="#unit-tier"><b>tier</b></a></code> <sub>read-only</sub> | <code>int</code> | Fighter tier, 1 to 6; 0 for a unit with none. |
| <code><a href="#unit-role"><b>role</b></a></code> <sub>read-only</sub> | <code>str</code> | The game's `inforole` field of its type; empty when the game sets none. |
| <code><a href="#unit-attack_type"><b>attack_type</b></a></code> <sub>read-only</sub> | <code>str</code> | Attack type, such as `atk_magic`. |
| <code><a href="#unit-armor_type"><b>armor_type</b></a></code> <sub>read-only</sub> | <code>str</code> | Armor type, such as `arm_heavy`. |
| <code><a href="#unit-evolves_to"><b>evolves_to</b></a></code> <sub>read-only</sub> | <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | The unit types this unit can upgrade into. |
| <code><a href="#unit-owner"><b>owner</b></a></code> <sub>read-only</sub> | <code><a href="#player-class">Player</a> &#124; None</code> | The owning [Player](API-World#player-class), or None for units no player owns (wave units, kings). |
| <code><a href="#unit-hp"><b>hp</b></a></code> <sub>read-only</sub> | <code>float</code> | Health now. |
| <code><a href="#unit-max_hp"><b>max_hp</b></a></code> <sub>read-only</sub> | <code>float</code> | Maximum health. |
| <code><a href="#unit-mana"><b>mana</b></a></code> <sub>read-only</sub> | <code>float</code> | Mana now. |
| <code><a href="#unit-max_mana"><b>max_mana</b></a></code> <sub>read-only</sub> | <code>float</code> | Maximum mana. |
| <code><a href="#unit-x"><b>x</b></a></code> <sub>read-only</sub> | <code>float</code> | Map x position. |
| <code><a href="#unit-z"><b>z</b></a></code> <sub>read-only</sub> | <code>float</code> | Map z position. |
| <code><a href="#unit-alive"><b>alive</b></a></code> <sub>read-only</sub> | <code>bool</code> | True while the unit is alive. |
| <code><a href="#unit-hidden"><b>hidden</b></a></code> <sub>read-only</sub> | <code>bool</code> | True for a placed fighter the game hides while its wave fighter fights. |
| <code><a href="#unit-upgrades"><b>upgrades</b></a></code> <sub>read-only</sub> | <code>list[str]</code> | Upgrade ids bought for this unit. |
| <code><a href="#unit-researches"><b>researches</b></a></code> <sub>read-only</sub> | <code>list[str]</code> | Research ids that apply to this unit. |
| <code><a href="#unit-abilities"><b>abilities</b></a></code> <sub>read-only</sub> | <code>list[str]</code> | Extra abilities on the unit, such as the one a legion spell grants. |
| <code><a href="#unit-buffs"><b>buffs</b></a></code> <sub>read-only</sub> | <code>dict[str, int]</code> | <code>{buff&#95;type:&nbsp;stacks}</code> on the unit now. |
| <code><a href="#unit-spell"><b>spell</b></a></code> <sub>read-only</sub> | <code><a href="API-Game-data#spellinfo-class">SpellInfo</a> &#124; None</code> | The [SpellInfo](API-Game-data#spellinfo-class) of the legion spell placed on this fighter, or None. |
| <code><a href="#unit-target"><b>target</b></a></code> <sub>read-only</sub> | <code><a href="#unit-class">Unit</a> &#124; None</code> | The unit this one attacks, or None. |
| <code><a href="#unit-targeted_by"><b>targeted_by</b></a></code> <sub>read-only</sub> | <code>list[<a href="#unit-class">Unit</a>]</code> | The units attacking this one. |
| <code><a href="#unit-placed"><b>placed</b></a></code> <sub>read-only</sub> | <code><a href="#unit-class">Unit</a> &#124; None</code> | For a wave fighter, the placed fighter it fights for; else None. |
| <code><a href="#unit-wave_fighter"><b>wave_fighter</b></a></code> <sub>read-only</sub> | <code><a href="#unit-class">Unit</a> &#124; None</code> | For a placed fighter, the unit that fights for it during a wave; else None. |
| <code><a href="#unit-area"><b>area</b></a></code> <sub>read-only</sub> | <code><a href="#area-class">Area</a> &#124; None</code> | The lane the unit stands in, or None. |

### Property documentation

<a id="unit-id"></a>

<div class="api-signature" markdown="1">

```python
# Its id; a new unit may take it once this one is gone.
id: int
```

</div>

<a id="unit-valid"></a>

<div class="api-signature" markdown="1">

```python
# False once the unit died or a new unit took its id.
valid: bool  # read-only
```

</div>

<a id="unit-type"></a>

<div class="api-signature" markdown="1">

```python
# The unit type id, for example peewee_unit_id.
type: str  # read-only
```

</div>

<a id="unit-kind"></a>

<div class="api-signature" markdown="1">

```python
# fighter, wave_fighter, worker, king, mercenary, wave or other.
kind: str  # read-only
```

</div>

<a id="unit-info"></a>

<div class="api-signature" markdown="1">

```python
# The UnitInfo of the unit's type.
info: UnitInfo | None  # read-only
```

</div>

<a id="unit-name"></a>

<div class="api-signature" markdown="1">

```python
# Display name, for example Peewee.
name: str  # read-only
```

</div>

<a id="unit-legion"></a>

<div class="api-signature" markdown="1">

```python
# Legion name, for example Element (empty for units without one).
legion: str  # read-only
```

</div>

<a id="unit-tier"></a>

<div class="api-signature" markdown="1">

```python
# Fighter tier, 1 to 6; 0 for a unit with none.
tier: int  # read-only
```

</div>

<a id="unit-role"></a>

<div class="api-signature" markdown="1">

```python
# The game's inforole field of its type; empty when the game sets none.
role: str  # read-only
```

</div>

<a id="unit-attack_type"></a>

<div class="api-signature" markdown="1">

```python
# Attack type, such as atk_magic.
attack_type: str  # read-only
```

</div>

<a id="unit-armor_type"></a>

<div class="api-signature" markdown="1">

```python
# Armor type, such as arm_heavy.
armor_type: str  # read-only
```

</div>

<a id="unit-evolves_to"></a>

<div class="api-signature" markdown="1">

```python
# The unit types this unit can upgrade into.
evolves_to: list[UnitInfo]  # read-only
```

</div>

<a id="unit-owner"></a>

<div class="api-signature" markdown="1">

```python
# The owning Player, or None for units no player owns (wave units, kings).
owner: Player | None  # read-only
```

</div>

<a id="unit-hp"></a>

<div class="api-signature" markdown="1">

```python
# Health now.
hp: float  # read-only
```

</div>

<a id="unit-max_hp"></a>

<div class="api-signature" markdown="1">

```python
# Maximum health.
max_hp: float  # read-only
```

</div>

<a id="unit-mana"></a>

<div class="api-signature" markdown="1">

```python
# Mana now.
mana: float  # read-only
```

</div>

<a id="unit-max_mana"></a>

<div class="api-signature" markdown="1">

```python
# Maximum mana.
max_mana: float  # read-only
```

</div>

<a id="unit-x"></a>

<div class="api-signature" markdown="1">

```python
# Map x position.
x: float  # read-only
```

</div>

<a id="unit-z"></a>

<div class="api-signature" markdown="1">

```python
# Map z position.
z: float  # read-only
```

</div>

<a id="unit-alive"></a>

<div class="api-signature" markdown="1">

```python
# True while the unit is alive.
alive: bool  # read-only
```

</div>

<a id="unit-hidden"></a>

<div class="api-signature" markdown="1">

```python
# True for a placed fighter the game hides while its wave fighter fights.
hidden: bool  # read-only
```

</div>

<a id="unit-upgrades"></a>

<div class="api-signature" markdown="1">

```python
# Upgrade ids bought for this unit.
upgrades: list[str]  # read-only
```

</div>

<a id="unit-researches"></a>

<div class="api-signature" markdown="1">

```python
# Research ids that apply to this unit.
researches: list[str]  # read-only
```

</div>

<a id="unit-abilities"></a>

<div class="api-signature" markdown="1">

```python
# Extra abilities on the unit, such as the one a legion spell grants.
abilities: list[str]  # read-only
```

</div>

<a id="unit-buffs"></a>

<div class="api-signature" markdown="1">

```python
# {buff_type: stacks} on the unit now.
buffs: dict[str, int]  # read-only
```

</div>

<a id="unit-spell"></a>

<div class="api-signature" markdown="1">

```python
# The SpellInfo of the legion spell placed on this fighter, or None.
spell: SpellInfo | None  # read-only
```

</div>

<a id="unit-target"></a>

<div class="api-signature" markdown="1">

```python
# The unit this one attacks, or None.
target: Unit | None  # read-only
```

</div>

<a id="unit-targeted_by"></a>

<div class="api-signature" markdown="1">

```python
# The units attacking this one.
targeted_by: list[Unit]  # read-only
```

</div>

<a id="unit-placed"></a>

<div class="api-signature" markdown="1">

```python
# For a wave fighter, the placed fighter it fights for; else None.
placed: Unit | None  # read-only
```

</div>

<a id="unit-wave_fighter"></a>

<div class="api-signature" markdown="1">

```python
# For a placed fighter, the unit that fights for it during a wave; else
# None.
wave_fighter: Unit | None  # read-only
```

</div>

<a id="unit-area"></a>

<div class="api-signature" markdown="1">

```python
# The lane the unit stands in, or None.
area: Area | None  # read-only
```

</div>

<a id="player-class"></a>

<div class="api-signature" markdown="1">

```python
# A player in the game. Members read this frame's values.
class Player
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#player-slot"><b>slot</b></a></code> | <code>int</code> | Its slot, 1 to 8. |
| <code><a href="#player-name"><b>name</b></a></code> <sub>read-only</sub> | <code>str</code> | Display name. |
| <code><a href="#player-is_local"><b>is_local</b></a></code> <sub>read-only</sub> | <code>bool</code> | True for the player this client controls. |
| <code><a href="#player-team"><b>team</b></a></code> <sub>read-only</sub> | <code><a href="#team-class">Team</a> &#124; None</code> | The player's [Team](API-World#team-class). |
| <code><a href="#player-teammates"><b>teammates</b></a></code> <sub>read-only</sub> | <code>list[<a href="#player-class">Player</a>]</code> | The other players of the team. |
| <code><a href="#player-attacking"><b>attacking</b></a></code> <sub>read-only</sub> | <code><a href="#player-class">Player</a> &#124; None</code> | The player this one sends to. |
| <code><a href="#player-defending"><b>defending</b></a></code> <sub>read-only</sub> | <code><a href="#player-class">Player</a> &#124; None</code> | The player sending to this one. |
| <code><a href="#player-gold"><b>gold</b></a></code> <sub>read-only</sub> | <code>int</code> | Gold now. |
| <code><a href="#player-mythium"><b>mythium</b></a></code> <sub>read-only</sub> | <code>int</code> | Mythium now. |
| <code><a href="#player-income"><b>income</b></a></code> <sub>read-only</sub> | <code>int</code> | Income. |
| <code><a href="#player-workers"><b>workers</b></a></code> <sub>read-only</sub> | <code>float</code> | Worker count (fractional while one trains). |
| <code><a href="#player-food"><b>food</b></a></code> <sub>read-only</sub> | <code>int</code> | Food used. |
| <code><a href="#player-food_cap"><b>food_cap</b></a></code> <sub>read-only</sub> | <code>int</code> | Food available. |
| <code><a href="#player-value"><b>value</b></a></code> <sub>read-only</sub> | <code>int</code> | Fighter value. |
| <code><a href="#player-connected"><b>connected</b></a></code> <sub>read-only</sub> | <code>bool</code> | True while connected. |
| <code><a href="#player-afk"><b>afk</b></a></code> <sub>read-only</sub> | <code>bool</code> | True when marked away from keyboard. |
| <code><a href="#player-legion"><b>legion</b></a></code> <sub>read-only</sub> | <code><a href="API-Game-data#legioninfo-class">LegionInfo</a> &#124; None</code> | The [LegionInfo](API-Game-data#legioninfo-class) of the chosen legion, or None. |
| <code><a href="#player-mastermind"><b>mastermind</b></a></code> <sub>read-only</sub> | <code><a href="API-Game-data#mastermindinfo-class">MastermindInfo</a> &#124; None</code> | The [MastermindInfo](API-Game-data#mastermindinfo-class) of the playstyle, or None. |
| <code><a href="#player-spell"><b>spell</b></a></code> <sub>read-only</sub> | <code><a href="API-Game-data#spellinfo-class">SpellInfo</a> &#124; None</code> | The [SpellInfo](API-Game-data#spellinfo-class) of the chosen legion spell, or None. |
| <code><a href="#player-rolls"><b>rolls</b></a></code> <sub>read-only</sub> | <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | The fighters this player can build (a Mastermind roll). |
| <code><a href="#player-king_upgrades"><b>king_upgrades</b></a></code> <sub>read-only</sub> | <code>dict[str, int]</code> | <code>{"attack":&nbsp;n,&nbsp;"regen":&nbsp;n,&nbsp;"spell":&nbsp;n}</code> levels bought. |
| <code><a href="#player-lane"><b>lane</b></a></code> <sub>read-only</sub> | <code><a href="#area-class">Area</a></code> | The player's lane as an [Area](API-World#area-class). |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#player-units"><b>units</b></a>(**filters)</code> | <code>list[<a href="#unit-class">Unit</a>]</code> | The player's units. |
| <code><a href="#player-fighters"><b>fighters</b></a>(**filters)</code> | <code>list[<a href="#unit-class">Unit</a>]</code> | The player's placed fighters. |
| <code><a href="#player-workers_units"><b>workers_units</b></a>()</code> | <code>list[<a href="#unit-class">Unit</a>]</code> | The player's worker units. |
| <code><a href="#player-mercenaries_sent"><b>mercenaries_sent</b></a>(wave: int &#124; None = None)</code> | <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | The types of the mercenaries this player sent, in one wave or in every wave. |
| <code><a href="#player-mercenaries_received"><b>mercenaries_received</b></a>(wave: int &#124; None = None)</code> | <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | The types of the mercenaries sent at this player, in one wave or in every wave. |
| <code><a href="#player-leaked"><b>leaked</b></a>(wave: int &#124; None = None)</code> | <code>float</code> | Leaked percent for a wave. |
| <code><a href="#player-selected"><b>selected</b></a>()</code> | <code>list[<a href="#unit-class">Unit</a>]</code> | The units this player has selected; empty for other players (the game keeps only yours). |

### Property documentation

<a id="player-slot"></a>

<div class="api-signature" markdown="1">

```python
# Its slot, 1 to 8.
slot: int
```

</div>

<a id="player-name"></a>

<div class="api-signature" markdown="1">

```python
# Display name.
name: str  # read-only
```

</div>

<a id="player-is_local"></a>

<div class="api-signature" markdown="1">

```python
# True for the player this client controls.
is_local: bool  # read-only
```

</div>

<a id="player-team"></a>

<div class="api-signature" markdown="1">

```python
# The player's Team.
team: Team | None  # read-only
```

</div>

<a id="player-teammates"></a>

<div class="api-signature" markdown="1">

```python
# The other players of the team.
teammates: list[Player]  # read-only
```

</div>

<a id="player-attacking"></a>

<div class="api-signature" markdown="1">

```python
# The player this one sends to.
attacking: Player | None  # read-only
```

</div>

<a id="player-defending"></a>

<div class="api-signature" markdown="1">

```python
# The player sending to this one.
defending: Player | None  # read-only
```

</div>

<a id="player-gold"></a>

<div class="api-signature" markdown="1">

```python
# Gold now.
gold: int  # read-only
```

</div>

<a id="player-mythium"></a>

<div class="api-signature" markdown="1">

```python
# Mythium now.
mythium: int  # read-only
```

</div>

<a id="player-income"></a>

<div class="api-signature" markdown="1">

```python
# Income.
income: int  # read-only
```

</div>

<a id="player-workers"></a>

<div class="api-signature" markdown="1">

```python
# Worker count (fractional while one trains).
workers: float  # read-only
```

</div>

<a id="player-food"></a>

<div class="api-signature" markdown="1">

```python
# Food used.
food: int  # read-only
```

</div>

<a id="player-food_cap"></a>

<div class="api-signature" markdown="1">

```python
# Food available.
food_cap: int  # read-only
```

</div>

<a id="player-value"></a>

<div class="api-signature" markdown="1">

```python
# Fighter value.
value: int  # read-only
```

</div>

<a id="player-connected"></a>

<div class="api-signature" markdown="1">

```python
# True while connected.
connected: bool  # read-only
```

</div>

<a id="player-afk"></a>

<div class="api-signature" markdown="1">

```python
# True when marked away from keyboard.
afk: bool  # read-only
```

</div>

<a id="player-legion"></a>

<div class="api-signature" markdown="1">

```python
# The LegionInfo of the chosen legion, or None.
legion: LegionInfo | None  # read-only
```

</div>

<a id="player-mastermind"></a>

<div class="api-signature" markdown="1">

```python
# The MastermindInfo of the playstyle, or None.
mastermind: MastermindInfo | None  # read-only
```

</div>

<a id="player-spell"></a>

<div class="api-signature" markdown="1">

```python
# The SpellInfo of the chosen legion spell, or None.
spell: SpellInfo | None  # read-only
```

</div>

<a id="player-rolls"></a>

<div class="api-signature" markdown="1">

```python
# The fighters this player can build (a Mastermind roll).
rolls: list[UnitInfo]  # read-only
```

</div>

<a id="player-king_upgrades"></a>

<div class="api-signature" markdown="1">

```python
# {"attack": n, "regen": n, "spell": n} levels bought.
king_upgrades: dict[str, int]  # read-only
```

</div>

<a id="player-lane"></a>

<div class="api-signature" markdown="1">

```python
# The player's lane as an Area.
lane: Area  # read-only
```

</div>

### Method documentation

<a id="player-units"></a>

<div class="api-signature" markdown="1">

```python
# The player's units.
def units(**filters) -> list[Unit]
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>**filters</code> |  | any keywords | Any filters of [units](API-World#units), as keywords. |

</details>

<a id="player-fighters"></a>

<div class="api-signature" markdown="1">

```python
# The player's placed fighters.
def fighters(**filters) -> list[Unit]
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>**filters</code> |  | any keywords | Any filters of [units](API-World#units), as keywords. |

</details>

<a id="player-workers_units"></a>

<div class="api-signature" markdown="1">

```python
# The player's worker units.
def workers_units() -> list[Unit]
```

</div>

<a id="player-mercenaries_sent"></a>

<div class="api-signature" markdown="1">

```python
# The types of the mercenaries this player sent, in one wave or in every
# wave.
def mercenaries_sent(wave: int | None = None) -> list[UnitInfo]
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>wave</code> | <code>int &#124; None</code> | <code>None</code> | The wave's number. None: every wave, in order. |

</details>

<a id="player-mercenaries_received"></a>

<div class="api-signature" markdown="1">

```python
# The types of the mercenaries sent at this player, in one wave or in every
# wave.
def mercenaries_received(wave: int | None = None) -> list[UnitInfo]
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>wave</code> | <code>int &#124; None</code> | <code>None</code> | The wave's number. None: every wave, in order. |

</details>

<a id="player-leaked"></a>

<div class="api-signature" markdown="1">

```python
# Leaked percent for a wave.
def leaked(wave: int | None = None) -> float
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>wave</code> | <code>int &#124; None</code> | <code>None</code> | The wave's number. None: the current wave. |

</details>

<a id="player-selected"></a>

<div class="api-signature" markdown="1">

```python
# The units this player has selected; empty for other players (the game
# keeps only yours).
def selected() -> list[Unit]
```

</div>

<a id="team-class"></a>

<div class="api-signature" markdown="1">

```python
# A team: its players and its king.
class Team
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#team-id"><b>id</b></a></code> | <code>int</code> | Its id. |
| <code><a href="#team-players"><b>players</b></a></code> <sub>read-only</sub> | <code>list[<a href="#player-class">Player</a>]</code> | The team's players. |
| <code><a href="#team-king"><b>king</b></a></code> <sub>read-only</sub> | <code><a href="#unit-class">Unit</a> &#124; None</code> | The team's king as a [Unit](API-World#unit-class), or None. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#team-leaked"><b>leaked</b></a>(wave: int &#124; None = None)</code> | <code>float</code> | Sum of the players' leaked percent for a wave. |

### Property documentation

<a id="team-id"></a>

<div class="api-signature" markdown="1">

```python
# Its id.
id: int
```

</div>

<a id="team-players"></a>

<div class="api-signature" markdown="1">

```python
# The team's players.
players: list[Player]  # read-only
```

</div>

<a id="team-king"></a>

<div class="api-signature" markdown="1">

```python
# The team's king as a Unit, or None.
king: Unit | None  # read-only
```

</div>

### Method documentation

<a id="team-leaked"></a>

<div class="api-signature" markdown="1">

```python
# Sum of the players' leaked percent for a wave.
def leaked(wave: int | None = None) -> float
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>wave</code> | <code>int &#124; None</code> | <code>None</code> | The wave's number. None: the current wave. |

</details>

---

[Previous: User interface](API-User-interface) | [Next: Events](Events)
