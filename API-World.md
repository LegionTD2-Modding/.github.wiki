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

| Returns | Function | Description |
|---|---|---|
| <code>list[<a href="#player-class">Player</a>]</code> | <code><a href="#players"><b>players</b></a>()</code> | Every playing player. |
| <code><a href="#player-class">Player</a> &#124; None</code> | <code><a href="#player"><b>player</b></a>(slot: int &#124; None = ...)</code> | The [Player](API-World#player-class) in `slot`, or None. |
| <code>list[<a href="#team-class">Team</a>]</code> | <code><a href="#teams"><b>teams</b></a>()</code> | Every team. |
| <code><a href="#unit-class">Unit</a> &#124; None</code> | <code><a href="#unit"><b>unit</b></a>(unit_id: int)</code> | The [Unit](API-World#unit-class) with this id now, or None. |
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#units"><b>units</b></a>(kind: str &#124; None = None, type: str &#124; None = None, name: str &#124; None = None, legion: str &#124; None = None, tier: int &#124; None = None, role: str &#124; None = None, spell: str &#124; None = None, buff: str &#124; None = None, attack_type: str &#124; None = None, armor_type: str &#124; None = None, owner: <a href="#player-class">Player</a> &#124; int &#124; None = None, wave: bool &#124; None = None, near: tuple[float, float, float] &#124; None = None, where: Callable[[<a href="#unit-class">Unit</a>], bool] &#124; None = None)</code> | Every unit matching each filter given; a filter left None matches every unit. |

## Values

| Type | Value | Description |
|---|---|---|
| <code>int</code> | <code><a href="#wave"><b>wave</b></a></code> <sub>read-only</sub> | The wave being played or built for; 0 outside a game. |
| <code>str</code> | <code><a href="#phase"><b>phase</b></a></code> <sub>read-only</sub> | `"build"` or `"fight"`; `"none"` outside a game. |
| <code><a href="API-Game-data#waveinfo-class">WaveInfo</a> &#124; None</code> | <code><a href="#wave_info"><b>wave_info</b></a></code> <sub>read-only</sub> | The [WaveInfo](API-Game-data#waveinfo-class) of `wave`, or None. |

## Detailed description

Values are read once per frame and cached (and read again when a unit appears or dies within the
frame), so loops over many units cost one read. A
[Unit](API-World#unit-class) handle follows one unit: once that unit dies or a new unit takes its id, reading it
raises [UnitGone](API-Errors#unitgone-class).

## Function documentation

<a id="players"></a>

### `players`

<div class="api-signature" markdown="1">

```python
def players() -> list[Player]
```

</div>

Every playing player.

<a id="player"></a>

### `player`

<details class="api-signature" markdown="1">
<summary><code><b>player</b>(slot) -&gt; Player | None</code></summary>

```python
def player(slot: int | None = ...) -> Player | None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>slot</code> | <code>int &#124; None</code> | <code>...</code> | The player's slot, 1 to 8. Left out: the player this client controls. |

</details>

The [Player](API-World#player-class) in `slot`, or None.

Without a slot, the player this client controls (None outside a game).

<a id="teams"></a>

### `teams`

<div class="api-signature" markdown="1">

```python
def teams() -> list[Team]
```

</div>

Every team.

<a id="unit"></a>

### `unit`

<details class="api-signature" markdown="1">
<summary><code><b>unit</b>(unit_id) -&gt; Unit | None</code></summary>

```python
def unit(unit_id: int) -> Unit | None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit_id</code> | <code>int</code> | required | The unit's id. |

</details>

The [Unit](API-World#unit-class) with this id now, or None.

<a id="units"></a>

### `units`

<details class="api-signature" markdown="1">
<summary><code><b>units</b>(kind, type, name, legion, tier, role, spell, buff, attack_type, armor_type, owner, wave, near, where) -&gt; list[Unit]</code></summary>

```python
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

Every unit matching each filter given; a filter left None matches every unit.

## Value documentation

<a id="wave"></a>

### `wave`

<div class="api-signature" markdown="1">

```python
wave: int  # read-only
```

</div>

The wave being played or built for; 0 outside a game.

<a id="phase"></a>

### `phase`

<div class="api-signature" markdown="1">

```python
phase: str  # read-only
```

</div>

`"build"` or `"fight"`; `"none"` outside a game.

<a id="wave_info"></a>

### `wave_info`

<div class="api-signature" markdown="1">

```python
wave_info: WaveInfo | None  # read-only
```

</div>

The [WaveInfo](API-Game-data#waveinfo-class) of `wave`, or None.

<a id="area-class"></a>

## Area class

A rectangle of the map, such as a player's lane.

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#area-name"><b>name</b></a></code> | Its name, such as <code>lane&nbsp;1</code>. |
| <code><a href="#player-class">Player</a> &#124; None</code> | <code><a href="#area-owner"><b>owner</b></a></code> | The player it belongs to, or None. |

| Returns | Method | Description |
|---|---|---|
| <code>bool</code> | <code><a href="#area-contains"><b>contains</b></a>(x: float, z: float)</code> | True when map point <code>(x,&nbsp;z)</code> is inside. |
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#area-units"><b>units</b></a>(**filters)</code> | The units standing in this area. |

### Property documentation

<a id="area-name"></a>

#### `name`

<div class="api-signature" markdown="1">

```python
name: str
```

</div>

Its name, such as <code>lane&nbsp;1</code>.

<a id="area-owner"></a>

#### `owner`

<div class="api-signature" markdown="1">

```python
owner: Player | None
```

</div>

The player it belongs to, or None.

### Method documentation

<a id="area-contains"></a>

#### `contains`

<details class="api-signature" markdown="1">
<summary><code><b>contains</b>(x, z) -&gt; bool</code></summary>

```python
def contains(x: float, z: float) -> bool
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |

</details>

True when map point <code>(x,&nbsp;z)</code> is inside.

<a id="area-units"></a>

#### `units`

<details class="api-signature" markdown="1">
<summary><code><b>units</b>(**filters) -&gt; list[Unit]</code></summary>

```python
def units(**filters) -> list[Unit]
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>**filters</code> |  | any keywords | Any filters of [units](API-World#units), as keywords. |

</details>

The units standing in this area.

<a id="unit-class"></a>

## Unit class

One unit on the map. Members read this frame's values.

| Type | Property | Description |
|---|---|---|
| <code>int</code> | <code><a href="#unit-id"><b>id</b></a></code> | Its id; a new unit may take it once this one is gone. |
| <code>bool</code> | <code><a href="#unit-valid"><b>valid</b></a></code> <sub>read-only</sub> | False once the unit died or a new unit took its id. |
| <code>str</code> | <code><a href="#unit-type"><b>type</b></a></code> <sub>read-only</sub> | The unit type id, for example `peewee_unit_id`. |
| <code>str</code> | <code><a href="#unit-kind"><b>kind</b></a></code> <sub>read-only</sub> | `fighter`, `wave_fighter`, `worker`, `king`, `mercenary`, `wave` or `other`. |
| <code><a href="API-Game-data#unitinfo-class">UnitInfo</a> &#124; None</code> | <code><a href="#unit-info"><b>info</b></a></code> <sub>read-only</sub> | The [UnitInfo](API-Game-data#unitinfo-class) of the unit's type. |
| <code>str</code> | <code><a href="#unit-name"><b>name</b></a></code> <sub>read-only</sub> | Display name, for example `Peewee`. |
| <code>str</code> | <code><a href="#unit-legion"><b>legion</b></a></code> <sub>read-only</sub> | Legion name, for example `Element` (empty for units without one). |
| <code>int</code> | <code><a href="#unit-tier"><b>tier</b></a></code> <sub>read-only</sub> | Fighter tier, 1 to 6; 0 for a unit with none. |
| <code>str</code> | <code><a href="#unit-role"><b>role</b></a></code> <sub>read-only</sub> | The game's `inforole` field of its type; empty when the game sets none. |
| <code>str</code> | <code><a href="#unit-attack_type"><b>attack_type</b></a></code> <sub>read-only</sub> | Attack type, such as `atk_magic`. |
| <code>str</code> | <code><a href="#unit-armor_type"><b>armor_type</b></a></code> <sub>read-only</sub> | Armor type, such as `arm_heavy`. |
| <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | <code><a href="#unit-evolves_to"><b>evolves_to</b></a></code> <sub>read-only</sub> | The unit types this unit can upgrade into. |
| <code><a href="#player-class">Player</a> &#124; None</code> | <code><a href="#unit-owner"><b>owner</b></a></code> <sub>read-only</sub> | The owning [Player](API-World#player-class), or None for units no player owns (wave units, kings). |
| <code>float</code> | <code><a href="#unit-hp"><b>hp</b></a></code> <sub>read-only</sub> | Health now. |
| <code>float</code> | <code><a href="#unit-max_hp"><b>max_hp</b></a></code> <sub>read-only</sub> | Maximum health. |
| <code>float</code> | <code><a href="#unit-mana"><b>mana</b></a></code> <sub>read-only</sub> | Mana now. |
| <code>float</code> | <code><a href="#unit-max_mana"><b>max_mana</b></a></code> <sub>read-only</sub> | Maximum mana. |
| <code>float</code> | <code><a href="#unit-x"><b>x</b></a></code> <sub>read-only</sub> | Map x position. |
| <code>float</code> | <code><a href="#unit-z"><b>z</b></a></code> <sub>read-only</sub> | Map z position. |
| <code>bool</code> | <code><a href="#unit-alive"><b>alive</b></a></code> <sub>read-only</sub> | True while the unit is alive. |
| <code>bool</code> | <code><a href="#unit-hidden"><b>hidden</b></a></code> <sub>read-only</sub> | True for a placed fighter the game hides while its wave fighter fights. |
| <code>list[str]</code> | <code><a href="#unit-upgrades"><b>upgrades</b></a></code> <sub>read-only</sub> | Upgrade ids bought for this unit. |
| <code>list[str]</code> | <code><a href="#unit-researches"><b>researches</b></a></code> <sub>read-only</sub> | Research ids that apply to this unit. |
| <code>list[str]</code> | <code><a href="#unit-abilities"><b>abilities</b></a></code> <sub>read-only</sub> | Extra abilities on the unit, such as the one a legion spell grants. |
| <code>dict[str, int]</code> | <code><a href="#unit-buffs"><b>buffs</b></a></code> <sub>read-only</sub> | <code>{buff&#95;type:&nbsp;stacks}</code> on the unit now. |
| <code><a href="API-Game-data#spellinfo-class">SpellInfo</a> &#124; None</code> | <code><a href="#unit-spell"><b>spell</b></a></code> <sub>read-only</sub> | The [SpellInfo](API-Game-data#spellinfo-class) of the legion spell placed on this fighter, or None. |
| <code><a href="#unit-class">Unit</a> &#124; None</code> | <code><a href="#unit-target"><b>target</b></a></code> <sub>read-only</sub> | The unit this one attacks, or None. |
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#unit-targeted_by"><b>targeted_by</b></a></code> <sub>read-only</sub> | The units attacking this one. |
| <code><a href="#unit-class">Unit</a> &#124; None</code> | <code><a href="#unit-placed"><b>placed</b></a></code> <sub>read-only</sub> | For a wave fighter, the placed fighter it fights for; else None. |
| <code><a href="#unit-class">Unit</a> &#124; None</code> | <code><a href="#unit-wave_fighter"><b>wave_fighter</b></a></code> <sub>read-only</sub> | For a placed fighter, the unit that fights for it during a wave; else None. |
| <code><a href="#area-class">Area</a> &#124; None</code> | <code><a href="#unit-area"><b>area</b></a></code> <sub>read-only</sub> | The lane the unit stands in, or None. |

### Property documentation

<a id="unit-id"></a>

#### `id`

<div class="api-signature" markdown="1">

```python
id: int
```

</div>

Its id; a new unit may take it once this one is gone.

<a id="unit-valid"></a>

#### `valid`

<div class="api-signature" markdown="1">

```python
valid: bool  # read-only
```

</div>

False once the unit died or a new unit took its id.

<a id="unit-type"></a>

#### `type`

<div class="api-signature" markdown="1">

```python
type: str  # read-only
```

</div>

The unit type id, for example `peewee_unit_id`.

<a id="unit-kind"></a>

#### `kind`

<div class="api-signature" markdown="1">

```python
kind: str  # read-only
```

</div>

`fighter`, `wave_fighter`, `worker`, `king`, `mercenary`, `wave` or `other`.

<a id="unit-info"></a>

#### `info`

<div class="api-signature" markdown="1">

```python
info: UnitInfo | None  # read-only
```

</div>

The [UnitInfo](API-Game-data#unitinfo-class) of the unit's type.

<a id="unit-name"></a>

#### `name`

<div class="api-signature" markdown="1">

```python
name: str  # read-only
```

</div>

Display name, for example `Peewee`.

<a id="unit-legion"></a>

#### `legion`

<div class="api-signature" markdown="1">

```python
legion: str  # read-only
```

</div>

Legion name, for example `Element` (empty for units without one).

<a id="unit-tier"></a>

#### `tier`

<div class="api-signature" markdown="1">

```python
tier: int  # read-only
```

</div>

Fighter tier, 1 to 6; 0 for a unit with none.

<a id="unit-role"></a>

#### `role`

<div class="api-signature" markdown="1">

```python
role: str  # read-only
```

</div>

The game's `inforole` field of its type; empty when the game sets none.

<a id="unit-attack_type"></a>

#### `attack_type`

<div class="api-signature" markdown="1">

```python
attack_type: str  # read-only
```

</div>

Attack type, such as `atk_magic`.

<a id="unit-armor_type"></a>

#### `armor_type`

<div class="api-signature" markdown="1">

```python
armor_type: str  # read-only
```

</div>

Armor type, such as `arm_heavy`.

<a id="unit-evolves_to"></a>

#### `evolves_to`

<div class="api-signature" markdown="1">

```python
evolves_to: list[UnitInfo]  # read-only
```

</div>

The unit types this unit can upgrade into.

<a id="unit-owner"></a>

#### `owner`

<div class="api-signature" markdown="1">

```python
owner: Player | None  # read-only
```

</div>

The owning [Player](API-World#player-class), or None for units no player owns (wave units, kings).

<a id="unit-hp"></a>

#### `hp`

<div class="api-signature" markdown="1">

```python
hp: float  # read-only
```

</div>

Health now.

<a id="unit-max_hp"></a>

#### `max_hp`

<div class="api-signature" markdown="1">

```python
max_hp: float  # read-only
```

</div>

Maximum health.

<a id="unit-mana"></a>

#### `mana`

<div class="api-signature" markdown="1">

```python
mana: float  # read-only
```

</div>

Mana now.

<a id="unit-max_mana"></a>

#### `max_mana`

<div class="api-signature" markdown="1">

```python
max_mana: float  # read-only
```

</div>

Maximum mana.

<a id="unit-x"></a>

#### `x`

<div class="api-signature" markdown="1">

```python
x: float  # read-only
```

</div>

Map x position.

<a id="unit-z"></a>

#### `z`

<div class="api-signature" markdown="1">

```python
z: float  # read-only
```

</div>

Map z position.

<a id="unit-alive"></a>

#### `alive`

<div class="api-signature" markdown="1">

```python
alive: bool  # read-only
```

</div>

True while the unit is alive.

<a id="unit-hidden"></a>

#### `hidden`

<div class="api-signature" markdown="1">

```python
hidden: bool  # read-only
```

</div>

True for a placed fighter the game hides while its wave fighter fights.

<a id="unit-upgrades"></a>

#### `upgrades`

<div class="api-signature" markdown="1">

```python
upgrades: list[str]  # read-only
```

</div>

Upgrade ids bought for this unit.

<a id="unit-researches"></a>

#### `researches`

<div class="api-signature" markdown="1">

```python
researches: list[str]  # read-only
```

</div>

Research ids that apply to this unit.

<a id="unit-abilities"></a>

#### `abilities`

<div class="api-signature" markdown="1">

```python
abilities: list[str]  # read-only
```

</div>

Extra abilities on the unit, such as the one a legion spell grants.

<a id="unit-buffs"></a>

#### `buffs`

<div class="api-signature" markdown="1">

```python
buffs: dict[str, int]  # read-only
```

</div>

<code>{buff&#95;type:&nbsp;stacks}</code> on the unit now.

<a id="unit-spell"></a>

#### `spell`

<div class="api-signature" markdown="1">

```python
spell: SpellInfo | None  # read-only
```

</div>

The [SpellInfo](API-Game-data#spellinfo-class) of the legion spell placed on this fighter, or None.

<a id="unit-target"></a>

#### `target`

<div class="api-signature" markdown="1">

```python
target: Unit | None  # read-only
```

</div>

The unit this one attacks, or None.

<a id="unit-targeted_by"></a>

#### `targeted_by`

<div class="api-signature" markdown="1">

```python
targeted_by: list[Unit]  # read-only
```

</div>

The units attacking this one.

<a id="unit-placed"></a>

#### `placed`

<div class="api-signature" markdown="1">

```python
placed: Unit | None  # read-only
```

</div>

For a wave fighter, the placed fighter it fights for; else None.

<a id="unit-wave_fighter"></a>

#### `wave_fighter`

<div class="api-signature" markdown="1">

```python
wave_fighter: Unit | None  # read-only
```

</div>

For a placed fighter, the unit that fights for it during a wave; else None.

<a id="unit-area"></a>

#### `area`

<div class="api-signature" markdown="1">

```python
area: Area | None  # read-only
```

</div>

The lane the unit stands in, or None.

<a id="player-class"></a>

## Player class

A player in the game. Members read this frame's values.

| Type | Property | Description |
|---|---|---|
| <code>int</code> | <code><a href="#player-slot"><b>slot</b></a></code> | Its slot, 1 to 8. |
| <code>str</code> | <code><a href="#player-name"><b>name</b></a></code> <sub>read-only</sub> | Display name. |
| <code>bool</code> | <code><a href="#player-is_local"><b>is_local</b></a></code> <sub>read-only</sub> | True for the player this client controls. |
| <code><a href="#team-class">Team</a> &#124; None</code> | <code><a href="#player-team"><b>team</b></a></code> <sub>read-only</sub> | The player's [Team](API-World#team-class). |
| <code>list[<a href="#player-class">Player</a>]</code> | <code><a href="#player-teammates"><b>teammates</b></a></code> <sub>read-only</sub> | The other players of the team. |
| <code><a href="#player-class">Player</a> &#124; None</code> | <code><a href="#player-attacking"><b>attacking</b></a></code> <sub>read-only</sub> | The player this one sends to. |
| <code><a href="#player-class">Player</a> &#124; None</code> | <code><a href="#player-defending"><b>defending</b></a></code> <sub>read-only</sub> | The player sending to this one. |
| <code>int</code> | <code><a href="#player-gold"><b>gold</b></a></code> <sub>read-only</sub> | Gold now. |
| <code>int</code> | <code><a href="#player-mythium"><b>mythium</b></a></code> <sub>read-only</sub> | Mythium now. |
| <code>int</code> | <code><a href="#player-income"><b>income</b></a></code> <sub>read-only</sub> | Income. |
| <code>float</code> | <code><a href="#player-workers"><b>workers</b></a></code> <sub>read-only</sub> | Worker count (fractional while one trains). |
| <code>int</code> | <code><a href="#player-food"><b>food</b></a></code> <sub>read-only</sub> | Food used. |
| <code>int</code> | <code><a href="#player-food_cap"><b>food_cap</b></a></code> <sub>read-only</sub> | Food available. |
| <code>int</code> | <code><a href="#player-value"><b>value</b></a></code> <sub>read-only</sub> | Fighter value. |
| <code>bool</code> | <code><a href="#player-connected"><b>connected</b></a></code> <sub>read-only</sub> | True while connected. |
| <code>bool</code> | <code><a href="#player-afk"><b>afk</b></a></code> <sub>read-only</sub> | True when marked away from keyboard. |
| <code><a href="API-Game-data#legioninfo-class">LegionInfo</a> &#124; None</code> | <code><a href="#player-legion"><b>legion</b></a></code> <sub>read-only</sub> | The [LegionInfo](API-Game-data#legioninfo-class) of the chosen legion, or None. |
| <code><a href="API-Game-data#mastermindinfo-class">MastermindInfo</a> &#124; None</code> | <code><a href="#player-mastermind"><b>mastermind</b></a></code> <sub>read-only</sub> | The [MastermindInfo](API-Game-data#mastermindinfo-class) of the playstyle, or None. |
| <code><a href="API-Game-data#spellinfo-class">SpellInfo</a> &#124; None</code> | <code><a href="#player-spell"><b>spell</b></a></code> <sub>read-only</sub> | The [SpellInfo](API-Game-data#spellinfo-class) of the chosen legion spell, or None. |
| <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | <code><a href="#player-rolls"><b>rolls</b></a></code> <sub>read-only</sub> | The fighters this player can build (a Mastermind roll). |
| <code>dict[str, int]</code> | <code><a href="#player-king_upgrades"><b>king_upgrades</b></a></code> <sub>read-only</sub> | <code>{"attack":&nbsp;n,&nbsp;"regen":&nbsp;n,&nbsp;"spell":&nbsp;n}</code> levels bought. |
| <code><a href="#area-class">Area</a></code> | <code><a href="#player-lane"><b>lane</b></a></code> <sub>read-only</sub> | The player's lane as an [Area](API-World#area-class). |

| Returns | Method | Description |
|---|---|---|
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#player-units"><b>units</b></a>(**filters)</code> | The player's units. |
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#player-fighters"><b>fighters</b></a>(**filters)</code> | The player's placed fighters. |
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#player-workers_units"><b>workers_units</b></a>()</code> | The player's worker units. |
| <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | <code><a href="#player-mercenaries_sent"><b>mercenaries_sent</b></a>(wave: int &#124; None = None)</code> | The types of the mercenaries this player sent, in one wave or in every wave. |
| <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | <code><a href="#player-mercenaries_received"><b>mercenaries_received</b></a>(wave: int &#124; None = None)</code> | The types of the mercenaries sent at this player, in one wave or in every wave. |
| <code>float</code> | <code><a href="#player-leaked"><b>leaked</b></a>(wave: int &#124; None = None)</code> | Leaked percent for a wave. |
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#player-selected"><b>selected</b></a>()</code> | The units this player has selected; empty for other players (the game keeps only yours). |

### Property documentation

<a id="player-slot"></a>

#### `slot`

<div class="api-signature" markdown="1">

```python
slot: int
```

</div>

Its slot, 1 to 8.

<a id="player-name"></a>

#### `name`

<div class="api-signature" markdown="1">

```python
name: str  # read-only
```

</div>

Display name.

<a id="player-is_local"></a>

#### `is_local`

<div class="api-signature" markdown="1">

```python
is_local: bool  # read-only
```

</div>

True for the player this client controls.

<a id="player-team"></a>

#### `team`

<div class="api-signature" markdown="1">

```python
team: Team | None  # read-only
```

</div>

The player's [Team](API-World#team-class).

<a id="player-teammates"></a>

#### `teammates`

<div class="api-signature" markdown="1">

```python
teammates: list[Player]  # read-only
```

</div>

The other players of the team.

<a id="player-attacking"></a>

#### `attacking`

<div class="api-signature" markdown="1">

```python
attacking: Player | None  # read-only
```

</div>

The player this one sends to.

<a id="player-defending"></a>

#### `defending`

<div class="api-signature" markdown="1">

```python
defending: Player | None  # read-only
```

</div>

The player sending to this one.

<a id="player-gold"></a>

#### `gold`

<div class="api-signature" markdown="1">

```python
gold: int  # read-only
```

</div>

Gold now.

<a id="player-mythium"></a>

#### `mythium`

<div class="api-signature" markdown="1">

```python
mythium: int  # read-only
```

</div>

Mythium now.

<a id="player-income"></a>

#### `income`

<div class="api-signature" markdown="1">

```python
income: int  # read-only
```

</div>

Income.

<a id="player-workers"></a>

#### `workers`

<div class="api-signature" markdown="1">

```python
workers: float  # read-only
```

</div>

Worker count (fractional while one trains).

<a id="player-food"></a>

#### `food`

<div class="api-signature" markdown="1">

```python
food: int  # read-only
```

</div>

Food used.

<a id="player-food_cap"></a>

#### `food_cap`

<div class="api-signature" markdown="1">

```python
food_cap: int  # read-only
```

</div>

Food available.

<a id="player-value"></a>

#### `value`

<div class="api-signature" markdown="1">

```python
value: int  # read-only
```

</div>

Fighter value.

<a id="player-connected"></a>

#### `connected`

<div class="api-signature" markdown="1">

```python
connected: bool  # read-only
```

</div>

True while connected.

<a id="player-afk"></a>

#### `afk`

<div class="api-signature" markdown="1">

```python
afk: bool  # read-only
```

</div>

True when marked away from keyboard.

<a id="player-legion"></a>

#### `legion`

<div class="api-signature" markdown="1">

```python
legion: LegionInfo | None  # read-only
```

</div>

The [LegionInfo](API-Game-data#legioninfo-class) of the chosen legion, or None.

<a id="player-mastermind"></a>

#### `mastermind`

<div class="api-signature" markdown="1">

```python
mastermind: MastermindInfo | None  # read-only
```

</div>

The [MastermindInfo](API-Game-data#mastermindinfo-class) of the playstyle, or None.

<a id="player-spell"></a>

#### `spell`

<div class="api-signature" markdown="1">

```python
spell: SpellInfo | None  # read-only
```

</div>

The [SpellInfo](API-Game-data#spellinfo-class) of the chosen legion spell, or None.

<a id="player-rolls"></a>

#### `rolls`

<div class="api-signature" markdown="1">

```python
rolls: list[UnitInfo]  # read-only
```

</div>

The fighters this player can build (a Mastermind roll).

<a id="player-king_upgrades"></a>

#### `king_upgrades`

<div class="api-signature" markdown="1">

```python
king_upgrades: dict[str, int]  # read-only
```

</div>

<code>{"attack":&nbsp;n,&nbsp;"regen":&nbsp;n,&nbsp;"spell":&nbsp;n}</code> levels bought.

<a id="player-lane"></a>

#### `lane`

<div class="api-signature" markdown="1">

```python
lane: Area  # read-only
```

</div>

The player's lane as an [Area](API-World#area-class).

### Method documentation

<a id="player-units"></a>

#### `units`

<details class="api-signature" markdown="1">
<summary><code><b>units</b>(**filters) -&gt; list[Unit]</code></summary>

```python
def units(**filters) -> list[Unit]
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>**filters</code> |  | any keywords | Any filters of [units](API-World#units), as keywords. |

</details>

The player's units.

<a id="player-fighters"></a>

#### `fighters`

<details class="api-signature" markdown="1">
<summary><code><b>fighters</b>(**filters) -&gt; list[Unit]</code></summary>

```python
def fighters(**filters) -> list[Unit]
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>**filters</code> |  | any keywords | Any filters of [units](API-World#units), as keywords. |

</details>

The player's placed fighters.

<a id="player-workers_units"></a>

#### `workers_units`

<div class="api-signature" markdown="1">

```python
def workers_units() -> list[Unit]
```

</div>

The player's worker units.

<a id="player-mercenaries_sent"></a>

#### `mercenaries_sent`

<details class="api-signature" markdown="1">
<summary><code><b>mercenaries_sent</b>(wave) -&gt; list[UnitInfo]</code></summary>

```python
def mercenaries_sent(wave: int | None = None) -> list[UnitInfo]
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>wave</code> | <code>int &#124; None</code> | <code>None</code> | The wave's number. None: every wave, in order. |

</details>

The types of the mercenaries this player sent, in one wave or in every wave.

<a id="player-mercenaries_received"></a>

#### `mercenaries_received`

<details class="api-signature" markdown="1">
<summary><code><b>mercenaries_received</b>(wave) -&gt; list[UnitInfo]</code></summary>

```python
def mercenaries_received(wave: int | None = None) -> list[UnitInfo]
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>wave</code> | <code>int &#124; None</code> | <code>None</code> | The wave's number. None: every wave, in order. |

</details>

The types of the mercenaries sent at this player, in one wave or in every wave.

<a id="player-leaked"></a>

#### `leaked`

<details class="api-signature" markdown="1">
<summary><code><b>leaked</b>(wave) -&gt; float</code></summary>

```python
def leaked(wave: int | None = None) -> float
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>wave</code> | <code>int &#124; None</code> | <code>None</code> | The wave's number. None: the current wave. |

</details>

Leaked percent for a wave.

<a id="player-selected"></a>

#### `selected`

<div class="api-signature" markdown="1">

```python
def selected() -> list[Unit]
```

</div>

The units this player has selected; empty for other players (the game keeps only yours).

<a id="team-class"></a>

## Team class

A team: its players and its king.

| Type | Property | Description |
|---|---|---|
| <code>int</code> | <code><a href="#team-id"><b>id</b></a></code> | Its id. |
| <code>list[<a href="#player-class">Player</a>]</code> | <code><a href="#team-players"><b>players</b></a></code> <sub>read-only</sub> | The team's players. |
| <code><a href="#unit-class">Unit</a> &#124; None</code> | <code><a href="#team-king"><b>king</b></a></code> <sub>read-only</sub> | The team's king as a [Unit](API-World#unit-class), or None. |

| Returns | Method | Description |
|---|---|---|
| <code>float</code> | <code><a href="#team-leaked"><b>leaked</b></a>(wave: int &#124; None = None)</code> | Sum of the players' leaked percent for a wave. |

### Property documentation

<a id="team-id"></a>

#### `id`

<div class="api-signature" markdown="1">

```python
id: int
```

</div>

Its id.

<a id="team-players"></a>

#### `players`

<div class="api-signature" markdown="1">

```python
players: list[Player]  # read-only
```

</div>

The team's players.

<a id="team-king"></a>

#### `king`

<div class="api-signature" markdown="1">

```python
king: Unit | None  # read-only
```

</div>

The team's king as a [Unit](API-World#unit-class), or None.

### Method documentation

<a id="team-leaked"></a>

#### `leaked`

<details class="api-signature" markdown="1">
<summary><code><b>leaked</b>(wave) -&gt; float</code></summary>

```python
def leaked(wave: int | None = None) -> float
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>wave</code> | <code>int &#124; None</code> | <code>None</code> | The wave's number. None: the current wave. |

</details>

Sum of the players' leaked percent for a wave.

---

[Previous: User interface](API-User-interface) | [Next: Events](Events)
