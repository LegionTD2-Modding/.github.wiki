# Game data

```python
from proleak import data
```

The game's data: units, legions, waves, mercenaries, legion spells, masterminds, king upgrades.

## Classes

| Class | Description |
|---|---|
| <code><a href="#unitinfo-class"><b>UnitInfo</b></a></code> | A unit type: a fighter, a mercenary, a wave unit, a worker or a king. |
| <code><a href="#legioninfo-class"><b>LegionInfo</b></a></code> | A legion (Element, Grove, ... Mastermind). |
| <code><a href="#waveinfo-class"><b>WaveInfo</b></a></code> | One of the waves: its number, name, unit type and count. |
| <code><a href="#spellinfo-class"><b>SpellInfo</b></a></code> | A legion spell, offered at wave 11. |
| <code><a href="#mastermindinfo-class"><b>MastermindInfo</b></a></code> | A Mastermind playstyle (Lock-In, Greed, Redraw, ...). |
| <code><a href="#kingupgradeinfo-class"><b>KingUpgradeInfo</b></a></code> | One of the three king upgrades: `attack`, `regen` or `spell`. |

## Functions

| Returns | Function | Description |
|---|---|---|
| <code><a href="#unitinfo-class">UnitInfo</a> &#124; None</code> | <code><a href="#unit"><b>unit</b></a>(unit_type: str)</code> | The [UnitInfo](API-Game-data#unitinfo-class) of `unit_type`, or None. |
| <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | <code><a href="#units"><b>units</b></a>(kind: str &#124; None = None, name: str &#124; None = None, legion: str &#124; None = None, tier: int &#124; None = None, role: str &#124; None = None, attack_type: str &#124; None = None, armor_type: str &#124; None = None, where: Callable[[<a href="#unitinfo-class">UnitInfo</a>], bool] &#124; None = None)</code> | Every unit type that matches each filter given; a filter left None matches every unit type. |
| <code><a href="#legioninfo-class">LegionInfo</a> &#124; None</code> | <code><a href="#legion"><b>legion</b></a>(legion_id: str)</code> | A [LegionInfo](API-Game-data#legioninfo-class) by id or name, or None. |
| <code>list[<a href="#legioninfo-class">LegionInfo</a>]</code> | <code><a href="#legions"><b>legions</b></a>()</code> | Every legion. |
| <code>list[<a href="#waveinfo-class">WaveInfo</a>]</code> | <code><a href="#waves"><b>waves</b></a>()</code> | Every wave, by number (the tables' template row, level 0, is left out). |
| <code><a href="#waveinfo-class">WaveInfo</a> &#124; None</code> | <code><a href="#wave"><b>wave</b></a>(number: int)</code> | The [WaveInfo](API-Game-data#waveinfo-class) of wave `number`, or None. |
| <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | <code><a href="#mercenaries"><b>mercenaries</b></a>()</code> | Every mercenary a player can send, cheapest first. |
| <code><a href="#spellinfo-class">SpellInfo</a> &#124; None</code> | <code><a href="#spell"><b>spell</b></a>(spell_id: str)</code> | A [SpellInfo](API-Game-data#spellinfo-class) by id or name, or None. |
| <code>list[<a href="#spellinfo-class">SpellInfo</a>]</code> | <code><a href="#spells"><b>spells</b></a>()</code> | Every legion spell. |
| <code><a href="#mastermindinfo-class">MastermindInfo</a> &#124; None</code> | <code><a href="#mastermind"><b>mastermind</b></a>(mastermind_id: str)</code> | A [MastermindInfo](API-Game-data#mastermindinfo-class) by id or name, or None. |
| <code>list[<a href="#mastermindinfo-class">MastermindInfo</a>]</code> | <code><a href="#masterminds"><b>masterminds</b></a>()</code> | Every Mastermind playstyle. |
| <code>list[<a href="#kingupgradeinfo-class">KingUpgradeInfo</a>]</code> | <code><a href="#king_upgrades"><b>king_upgrades</b></a>()</code> | The three king upgrades. |

## Detailed description

Values come from the game's own data tables, so they follow balance patches. Records are cached
for the session. Before the game has loaded its tables (early in the main menu) lookups return
None or empty lists.

## Function documentation

<a id="unit"></a>

### `unit`

<details class="api-signature" markdown="1">
<summary><code><b>unit</b>(unit_type) -&gt; UnitInfo | None</code></summary>

```python
def unit(unit_type: str) -> UnitInfo | None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit_type</code> | <code>str</code> | required | The unit type id, such as `peewee_unit_id`. |

</details>

The [UnitInfo](API-Game-data#unitinfo-class) of `unit_type`, or None.

<a id="units"></a>

### `units`

<details class="api-signature" markdown="1">
<summary><code><b>units</b>(kind, name, legion, tier, role, attack_type, armor_type, where) -&gt; list[UnitInfo]</code></summary>

```python
def units(
    kind: str | None = None,
    name: str | None = None,
    legion: str | None = None,
    tier: int | None = None,
    role: str | None = None,
    attack_type: str | None = None,
    armor_type: str | None = None,
    where: Callable[[UnitInfo], bool] | None = None,
) -> list[UnitInfo]
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>kind</code> | <code>str &#124; None</code> | <code>None</code> | Its `unit_class`: `"fighter"`, `"mercenary"`, `"wave"`, `"worker"`, `"king"` or `"other"`. |
| <code>name</code> | <code>str &#124; None</code> | <code>None</code> | A unit's name or id, ignoring case. |
| <code>legion</code> | <code>str &#124; None</code> | <code>None</code> | A legion's id or name, ignoring case. |
| <code>tier</code> | <code>int &#124; None</code> | <code>None</code> | The tier, 1 to 6. |
| <code>role</code> | <code>str &#124; None</code> | <code>None</code> | The game's `inforole`, ignoring case. |
| <code>attack_type</code> | <code>str &#124; None</code> | <code>None</code> | The attack type, such as `atk_pierce`, ignoring case. |
| <code>armor_type</code> | <code>str &#124; None</code> | <code>None</code> | The armor type, such as `arm_fortified`, ignoring case. |
| <code>where</code> | <code>Callable[[<a href="#unitinfo-class">UnitInfo</a>], bool] &#124; None</code> | <code>None</code> | Called with each unit type the other filters kept; keeps those it returns True for. |

</details>

Every unit type that matches each filter given; a filter left None matches every unit type.

<a id="legion"></a>

### `legion`

<details class="api-signature" markdown="1">
<summary><code><b>legion</b>(legion_id) -&gt; LegionInfo | None</code></summary>

```python
def legion(legion_id: str) -> LegionInfo | None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>legion_id</code> | <code>str</code> | required | The legion's id (`element_legion_id`) or its name, which ignores case. |

</details>

A [LegionInfo](API-Game-data#legioninfo-class) by id or name, or None.

<a id="legions"></a>

### `legions`

<div class="api-signature" markdown="1">

```python
def legions() -> list[LegionInfo]
```

</div>

Every legion.

<a id="waves"></a>

### `waves`

<div class="api-signature" markdown="1">

```python
def waves() -> list[WaveInfo]
```

</div>

Every wave, by number (the tables' template row, level 0, is left out).

<a id="wave"></a>

### `wave`

<details class="api-signature" markdown="1">
<summary><code><b>wave</b>(number) -&gt; WaveInfo | None</code></summary>

```python
def wave(number: int) -> WaveInfo | None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>number</code> | <code>int</code> | required | The wave's number, from 1. |

</details>

The [WaveInfo](API-Game-data#waveinfo-class) of wave `number`, or None.

<a id="mercenaries"></a>

### `mercenaries`

<div class="api-signature" markdown="1">

```python
def mercenaries() -> list[UnitInfo]
```

</div>

Every mercenary a player can send, cheapest first.

<a id="spell"></a>

### `spell`

<details class="api-signature" markdown="1">
<summary><code><b>spell</b>(spell_id) -&gt; SpellInfo | None</code></summary>

```python
def spell(spell_id: str) -> SpellInfo | None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>spell_id</code> | <code>str</code> | required | The legion spell's id or its name, which ignores case. |

</details>

A [SpellInfo](API-Game-data#spellinfo-class) by id or name, or None.

<a id="spells"></a>

### `spells`

<div class="api-signature" markdown="1">

```python
def spells() -> list[SpellInfo]
```

</div>

Every legion spell.

<a id="mastermind"></a>

### `mastermind`

<details class="api-signature" markdown="1">
<summary><code><b>mastermind</b>(mastermind_id) -&gt; MastermindInfo | None</code></summary>

```python
def mastermind(mastermind_id: str) -> MastermindInfo | None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>mastermind_id</code> | <code>str</code> | required | The mastermind's id or its name, which ignores case. |

</details>

A [MastermindInfo](API-Game-data#mastermindinfo-class) by id or name, or None.

<a id="masterminds"></a>

### `masterminds`

<div class="api-signature" markdown="1">

```python
def masterminds() -> list[MastermindInfo]
```

</div>

Every Mastermind playstyle.

<a id="king_upgrades"></a>

### `king_upgrades`

<div class="api-signature" markdown="1">

```python
def king_upgrades() -> list[KingUpgradeInfo]
```

</div>

The three king upgrades.

<a id="unitinfo-class"></a>

## UnitInfo class

A unit type: a fighter, a mercenary, a wave unit, a worker or a king.

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#unitinfo-id"><b>id</b></a></code> | Its id, such as `peewee_unit_id`. |
| <code>str</code> | <code><a href="#unitinfo-name"><b>name</b></a></code> | Its name in the game, such as `Peewee`. |
| <code>str</code> | <code><a href="#unitinfo-legion"><b>legion</b></a></code> | Its legion's id; empty for a unit of no legion. |
| <code>int</code> | <code><a href="#unitinfo-tier"><b>tier</b></a></code> | Its tier, 1 to 6; 0 for a unit with none. |
| <code>str</code> | <code><a href="#unitinfo-role"><b>role</b></a></code> | The game's `inforole` field; empty when the game sets none. |
| <code>str</code> | <code><a href="#unitinfo-unit_class"><b>unit_class</b></a></code> | `"fighter"`, `"mercenary"`, `"wave"`, `"worker"`, `"king"` or `"other"`. |
| <code>int</code> | <code><a href="#unitinfo-gold_cost"><b>gold_cost</b></a></code> | Gold to build or upgrade into it. |
| <code>int</code> | <code><a href="#unitinfo-mythium_cost"><b>mythium_cost</b></a></code> | Mythium to send it (a mercenary). |
| <code>int</code> | <code><a href="#unitinfo-food_cost"><b>food_cost</b></a></code> | Food it takes. |
| <code>int</code> | <code><a href="#unitinfo-value"><b>value</b></a></code> | Its value with the upgrades that lead to it. |
| <code>int</code> | <code><a href="#unitinfo-income"><b>income</b></a></code> | Income it gives when sent (a mercenary). |
| <code>str</code> | <code><a href="#unitinfo-attack_type"><b>attack_type</b></a></code> | Its attack type, such as `atk_pierce`. |
| <code>str</code> | <code><a href="#unitinfo-armor_type"><b>armor_type</b></a></code> | Its armor type, such as `arm_fortified`. |
| <code>list[str]</code> | <code><a href="#unitinfo-abilities"><b>abilities</b></a></code> | The ids of its abilities. |
| <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | <code><a href="#unitinfo-evolves_to"><b>evolves_to</b></a></code> <sub>read-only</sub> | The units this one upgrades into (a branch has several). |
| <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | <code><a href="#unitinfo-evolves_from"><b>evolves_from</b></a></code> <sub>read-only</sub> | The units that upgrade into this one. |

### Property documentation

<a id="unitinfo-id"></a>

#### `id`

<div class="api-signature" markdown="1">

```python
id: str
```

</div>

Its id, such as `peewee_unit_id`.

<a id="unitinfo-name"></a>

#### `name`

<div class="api-signature" markdown="1">

```python
name: str
```

</div>

Its name in the game, such as `Peewee`.

<a id="unitinfo-legion"></a>

#### `legion`

<div class="api-signature" markdown="1">

```python
legion: str
```

</div>

Its legion's id; empty for a unit of no legion.

<a id="unitinfo-tier"></a>

#### `tier`

<div class="api-signature" markdown="1">

```python
tier: int
```

</div>

Its tier, 1 to 6; 0 for a unit with none.

<a id="unitinfo-role"></a>

#### `role`

<div class="api-signature" markdown="1">

```python
role: str
```

</div>

The game's `inforole` field; empty when the game sets none.

<a id="unitinfo-unit_class"></a>

#### `unit_class`

<div class="api-signature" markdown="1">

```python
unit_class: str
```

</div>

`"fighter"`, `"mercenary"`, `"wave"`, `"worker"`, `"king"` or `"other"`.

<a id="unitinfo-gold_cost"></a>

#### `gold_cost`

<div class="api-signature" markdown="1">

```python
gold_cost: int
```

</div>

Gold to build or upgrade into it.

<a id="unitinfo-mythium_cost"></a>

#### `mythium_cost`

<div class="api-signature" markdown="1">

```python
mythium_cost: int
```

</div>

Mythium to send it (a mercenary).

<a id="unitinfo-food_cost"></a>

#### `food_cost`

<div class="api-signature" markdown="1">

```python
food_cost: int
```

</div>

Food it takes.

<a id="unitinfo-value"></a>

#### `value`

<div class="api-signature" markdown="1">

```python
value: int
```

</div>

Its value with the upgrades that lead to it.

<a id="unitinfo-income"></a>

#### `income`

<div class="api-signature" markdown="1">

```python
income: int
```

</div>

Income it gives when sent (a mercenary).

<a id="unitinfo-attack_type"></a>

#### `attack_type`

<div class="api-signature" markdown="1">

```python
attack_type: str
```

</div>

Its attack type, such as `atk_pierce`.

<a id="unitinfo-armor_type"></a>

#### `armor_type`

<div class="api-signature" markdown="1">

```python
armor_type: str
```

</div>

Its armor type, such as `arm_fortified`.

<a id="unitinfo-abilities"></a>

#### `abilities`

<div class="api-signature" markdown="1">

```python
abilities: list[str]
```

</div>

The ids of its abilities.

<a id="unitinfo-evolves_to"></a>

#### `evolves_to`

<div class="api-signature" markdown="1">

```python
evolves_to: list[UnitInfo]  # read-only
```

</div>

The units this one upgrades into (a branch has several).

<a id="unitinfo-evolves_from"></a>

#### `evolves_from`

<div class="api-signature" markdown="1">

```python
evolves_from: list[UnitInfo]  # read-only
```

</div>

The units that upgrade into this one.

<a id="legioninfo-class"></a>

## LegionInfo class

A legion (Element, Grove, ... Mastermind).

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#legioninfo-id"><b>id</b></a></code> | Its id, such as `element_legion_id`. |
| <code>str</code> | <code><a href="#legioninfo-name"><b>name</b></a></code> | Its name in the game. |
| <code>bool</code> | <code><a href="#legioninfo-playable"><b>playable</b></a></code> | Whether a player can pick it. |

| Returns | Method | Description |
|---|---|---|
| <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | <code><a href="#legioninfo-fighters"><b>fighters</b></a>()</code> | Every fighter of this legion, base units and upgrades. |

### Property documentation

<a id="legioninfo-id"></a>

#### `id`

<div class="api-signature" markdown="1">

```python
id: str
```

</div>

Its id, such as `element_legion_id`.

<a id="legioninfo-name"></a>

#### `name`

<div class="api-signature" markdown="1">

```python
name: str
```

</div>

Its name in the game.

<a id="legioninfo-playable"></a>

#### `playable`

<div class="api-signature" markdown="1">

```python
playable: bool
```

</div>

Whether a player can pick it.

### Method documentation

<a id="legioninfo-fighters"></a>

#### `fighters`

<div class="api-signature" markdown="1">

```python
def fighters() -> list[UnitInfo]
```

</div>

Every fighter of this legion, base units and upgrades.

<a id="waveinfo-class"></a>

## WaveInfo class

One of the waves: its number, name, unit type and count.

| Type | Property | Description |
|---|---|---|
| <code>int</code> | <code><a href="#waveinfo-number"><b>number</b></a></code> | Its number, from 1. |
| <code>str</code> | <code><a href="#waveinfo-name"><b>name</b></a></code> | Its name in the game, such as `Crabs`. |
| <code><a href="#unitinfo-class">UnitInfo</a> &#124; None</code> | <code><a href="#waveinfo-unit"><b>unit</b></a></code> | The unit type it sends. |
| <code>int</code> | <code><a href="#waveinfo-count"><b>count</b></a></code> | How many units it sends a lane. |
| <code>int</code> | <code><a href="#waveinfo-recommended_value"><b>recommended_value</b></a></code> | The value the game recommends a player hold for it. |

### Property documentation

<a id="waveinfo-number"></a>

#### `number`

<div class="api-signature" markdown="1">

```python
number: int
```

</div>

Its number, from 1.

<a id="waveinfo-name"></a>

#### `name`

<div class="api-signature" markdown="1">

```python
name: str
```

</div>

Its name in the game, such as `Crabs`.

<a id="waveinfo-unit"></a>

#### `unit`

<div class="api-signature" markdown="1">

```python
unit: UnitInfo | None
```

</div>

The unit type it sends.

<a id="waveinfo-count"></a>

#### `count`

<div class="api-signature" markdown="1">

```python
count: int
```

</div>

How many units it sends a lane.

<a id="waveinfo-recommended_value"></a>

#### `recommended_value`

<div class="api-signature" markdown="1">

```python
recommended_value: int
```

</div>

The value the game recommends a player hold for it.

<a id="spellinfo-class"></a>

## SpellInfo class

A legion spell, offered at wave 11.

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#spellinfo-id"><b>id</b></a></code> | Its id. |
| <code>str</code> | <code><a href="#spellinfo-name"><b>name</b></a></code> | Its name in the game. |
| <code>str</code> | <code><a href="#spellinfo-description"><b>description</b></a></code> | Its text in the game. |
| <code>str</code> | <code><a href="#spellinfo-category"><b>category</b></a></code> | Its category in the game's spell picker. |
| <code>str</code> | <code><a href="#spellinfo-ability"><b>ability</b></a></code> | The ability it puts on a fighter; empty for a spell put on none. |
| <code>bool</code> | <code><a href="#spellinfo-targets_fighter"><b>targets_fighter</b></a></code> | Whether it is put on one fighter. |

### Property documentation

<a id="spellinfo-id"></a>

#### `id`

<div class="api-signature" markdown="1">

```python
id: str
```

</div>

Its id.

<a id="spellinfo-name"></a>

#### `name`

<div class="api-signature" markdown="1">

```python
name: str
```

</div>

Its name in the game.

<a id="spellinfo-description"></a>

#### `description`

<div class="api-signature" markdown="1">

```python
description: str
```

</div>

Its text in the game.

<a id="spellinfo-category"></a>

#### `category`

<div class="api-signature" markdown="1">

```python
category: str
```

</div>

Its category in the game's spell picker.

<a id="spellinfo-ability"></a>

#### `ability`

<div class="api-signature" markdown="1">

```python
ability: str
```

</div>

The ability it puts on a fighter; empty for a spell put on none.

<a id="spellinfo-targets_fighter"></a>

#### `targets_fighter`

<div class="api-signature" markdown="1">

```python
targets_fighter: bool
```

</div>

Whether it is put on one fighter.

<a id="mastermindinfo-class"></a>

## MastermindInfo class

A Mastermind playstyle (Lock-In, Greed, Redraw, ...).

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#mastermindinfo-id"><b>id</b></a></code> | Its id. |
| <code>str</code> | <code><a href="#mastermindinfo-name"><b>name</b></a></code> | Its name in the game. |
| <code>str</code> | <code><a href="#mastermindinfo-description"><b>description</b></a></code> | Its text in the game. |

### Property documentation

<a id="mastermindinfo-id"></a>

#### `id`

<div class="api-signature" markdown="1">

```python
id: str
```

</div>

Its id.

<a id="mastermindinfo-name"></a>

#### `name`

<div class="api-signature" markdown="1">

```python
name: str
```

</div>

Its name in the game.

<a id="mastermindinfo-description"></a>

#### `description`

<div class="api-signature" markdown="1">

```python
description: str
```

</div>

Its text in the game.

<a id="kingupgradeinfo-class"></a>

## KingUpgradeInfo class

One of the three king upgrades: `attack`, `regen` or `spell`.

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#kingupgradeinfo-id"><b>id</b></a></code> | `"attack"`, `"regen"` or `"spell"`. |
| <code>str</code> | <code><a href="#kingupgradeinfo-research"><b>research</b></a></code> | The game's research id for it. |
| <code>str</code> | <code><a href="#kingupgradeinfo-name"><b>name</b></a></code> | Its name in the game. |

### Property documentation

<a id="kingupgradeinfo-id"></a>

#### `id`

<div class="api-signature" markdown="1">

```python
id: str
```

</div>

`"attack"`, `"regen"` or `"spell"`.

<a id="kingupgradeinfo-research"></a>

#### `research`

<div class="api-signature" markdown="1">

```python
research: str
```

</div>

The game's research id for it.

<a id="kingupgradeinfo-name"></a>

#### `name`

<div class="api-signature" markdown="1">

```python
name: str
```

</div>

Its name in the game.

---

[Previous: Game assets](API-Game-assets) | [Next: Game modes](API-Game-modes)
