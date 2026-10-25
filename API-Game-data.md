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

| Function | Returns | Description |
|---|---|---|
| <code><a href="#unit"><b>unit</b></a>(unit_type: str)</code> | <code><a href="#unitinfo-class">UnitInfo</a> &#124; None</code> | The [UnitInfo](API-Game-data#unitinfo-class) of `unit_type`, or None. |
| <code><a href="#units"><b>units</b></a>(kind: str &#124; None = None, name: str &#124; None = None, legion: str &#124; None = None, tier: int &#124; None = None, role: str &#124; None = None, attack_type: str &#124; None = None, armor_type: str &#124; None = None, where: Callable[[<a href="#unitinfo-class">UnitInfo</a>], bool] &#124; None = None)</code> | <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | Every unit type that matches each filter given; a filter left None matches every unit type. |
| <code><a href="#legion"><b>legion</b></a>(legion_id: str)</code> | <code><a href="#legioninfo-class">LegionInfo</a> &#124; None</code> | A [LegionInfo](API-Game-data#legioninfo-class) by id or name, or None. |
| <code><a href="#legions"><b>legions</b></a>()</code> | <code>list[<a href="#legioninfo-class">LegionInfo</a>]</code> | Every legion. |
| <code><a href="#waves"><b>waves</b></a>()</code> | <code>list[<a href="#waveinfo-class">WaveInfo</a>]</code> | Every wave, by number (the tables' template row, level 0, is left out). |
| <code><a href="#wave"><b>wave</b></a>(number: int)</code> | <code><a href="#waveinfo-class">WaveInfo</a> &#124; None</code> | The [WaveInfo](API-Game-data#waveinfo-class) of wave `number`, or None. |
| <code><a href="#mercenaries"><b>mercenaries</b></a>()</code> | <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | Every mercenary a player can send, cheapest first. |
| <code><a href="#spell"><b>spell</b></a>(spell_id: str)</code> | <code><a href="#spellinfo-class">SpellInfo</a> &#124; None</code> | A [SpellInfo](API-Game-data#spellinfo-class) by id or name, or None. |
| <code><a href="#spells"><b>spells</b></a>()</code> | <code>list[<a href="#spellinfo-class">SpellInfo</a>]</code> | Every legion spell. |
| <code><a href="#mastermind"><b>mastermind</b></a>(mastermind_id: str)</code> | <code><a href="#mastermindinfo-class">MastermindInfo</a> &#124; None</code> | A [MastermindInfo](API-Game-data#mastermindinfo-class) by id or name, or None. |
| <code><a href="#masterminds"><b>masterminds</b></a>()</code> | <code>list[<a href="#mastermindinfo-class">MastermindInfo</a>]</code> | Every Mastermind playstyle. |
| <code><a href="#king_upgrades"><b>king_upgrades</b></a>()</code> | <code>list[<a href="#kingupgradeinfo-class">KingUpgradeInfo</a>]</code> | The three king upgrades. |

## Detailed description

Values come from the game's own data tables, so they follow balance patches. Records are cached
for the session. Before the game has loaded its tables (early in the main menu) lookups return
None or empty lists.

## Function documentation

<a id="unit"></a>

<div class="api-signature" markdown="1">

```python
# The UnitInfo of unit_type, or None.
def unit(unit_type: str) -> UnitInfo | None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit_type</code> | <code>str</code> | required | The unit type id, such as `peewee_unit_id`. |

</details>

<a id="units"></a>

<div class="api-signature" markdown="1">

```python
# Every unit type that matches each filter given; a filter left None matches
# every unit type.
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

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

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

<a id="legion"></a>

<div class="api-signature" markdown="1">

```python
# A LegionInfo by id or name, or None.
def legion(legion_id: str) -> LegionInfo | None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>legion_id</code> | <code>str</code> | required | The legion's id (`element_legion_id`) or its name, which ignores case. |

</details>

<a id="legions"></a>

<div class="api-signature" markdown="1">

```python
# Every legion.
def legions() -> list[LegionInfo]
```

</div>

<a id="waves"></a>

<div class="api-signature" markdown="1">

```python
# Every wave, by number (the tables' template row, level 0, is left out).
def waves() -> list[WaveInfo]
```

</div>

<a id="wave"></a>

<div class="api-signature" markdown="1">

```python
# The WaveInfo of wave number, or None.
def wave(number: int) -> WaveInfo | None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>number</code> | <code>int</code> | required | The wave's number, from 1. |

</details>

<a id="mercenaries"></a>

<div class="api-signature" markdown="1">

```python
# Every mercenary a player can send, cheapest first.
def mercenaries() -> list[UnitInfo]
```

</div>

<a id="spell"></a>

<div class="api-signature" markdown="1">

```python
# A SpellInfo by id or name, or None.
def spell(spell_id: str) -> SpellInfo | None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>spell_id</code> | <code>str</code> | required | The legion spell's id or its name, which ignores case. |

</details>

<a id="spells"></a>

<div class="api-signature" markdown="1">

```python
# Every legion spell.
def spells() -> list[SpellInfo]
```

</div>

<a id="mastermind"></a>

<div class="api-signature" markdown="1">

```python
# A MastermindInfo by id or name, or None.
def mastermind(mastermind_id: str) -> MastermindInfo | None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>mastermind_id</code> | <code>str</code> | required | The mastermind's id or its name, which ignores case. |

</details>

<a id="masterminds"></a>

<div class="api-signature" markdown="1">

```python
# Every Mastermind playstyle.
def masterminds() -> list[MastermindInfo]
```

</div>

<a id="king_upgrades"></a>

<div class="api-signature" markdown="1">

```python
# The three king upgrades.
def king_upgrades() -> list[KingUpgradeInfo]
```

</div>

<a id="unitinfo-class"></a>

<div class="api-signature" markdown="1">

```python
# A unit type: a fighter, a mercenary, a wave unit, a worker or a king.
class UnitInfo
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#unitinfo-id"><b>id</b></a></code> | <code>str</code> | Its id, such as `peewee_unit_id`. |
| <code><a href="#unitinfo-name"><b>name</b></a></code> | <code>str</code> | Its name in the game, such as `Peewee`. |
| <code><a href="#unitinfo-legion"><b>legion</b></a></code> | <code>str</code> | Its legion's id; empty for a unit of no legion. |
| <code><a href="#unitinfo-tier"><b>tier</b></a></code> | <code>int</code> | Its tier, 1 to 6; 0 for a unit with none. |
| <code><a href="#unitinfo-role"><b>role</b></a></code> | <code>str</code> | The game's `inforole` field; empty when the game sets none. |
| <code><a href="#unitinfo-unit_class"><b>unit_class</b></a></code> | <code>str</code> | `"fighter"`, `"mercenary"`, `"wave"`, `"worker"`, `"king"` or `"other"`. |
| <code><a href="#unitinfo-gold_cost"><b>gold_cost</b></a></code> | <code>int</code> | Gold to build or upgrade into it. |
| <code><a href="#unitinfo-mythium_cost"><b>mythium_cost</b></a></code> | <code>int</code> | Mythium to send it (a mercenary). |
| <code><a href="#unitinfo-food_cost"><b>food_cost</b></a></code> | <code>int</code> | Food it takes. |
| <code><a href="#unitinfo-value"><b>value</b></a></code> | <code>int</code> | Its value with the upgrades that lead to it. |
| <code><a href="#unitinfo-income"><b>income</b></a></code> | <code>int</code> | Income it gives when sent (a mercenary). |
| <code><a href="#unitinfo-attack_type"><b>attack_type</b></a></code> | <code>str</code> | Its attack type, such as `atk_pierce`. |
| <code><a href="#unitinfo-armor_type"><b>armor_type</b></a></code> | <code>str</code> | Its armor type, such as `arm_fortified`. |
| <code><a href="#unitinfo-abilities"><b>abilities</b></a></code> | <code>list[str]</code> | The ids of its abilities. |
| <code><a href="#unitinfo-evolves_to"><b>evolves_to</b></a></code> <sub>read-only</sub> | <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | The units this one upgrades into (a branch has several). |
| <code><a href="#unitinfo-evolves_from"><b>evolves_from</b></a></code> <sub>read-only</sub> | <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | The units that upgrade into this one. |

### Property documentation

<a id="unitinfo-id"></a>

<div class="api-signature" markdown="1">

```python
# Its id, such as peewee_unit_id.
id: str
```

</div>

<a id="unitinfo-name"></a>

<div class="api-signature" markdown="1">

```python
# Its name in the game, such as Peewee.
name: str
```

</div>

<a id="unitinfo-legion"></a>

<div class="api-signature" markdown="1">

```python
# Its legion's id; empty for a unit of no legion.
legion: str
```

</div>

<a id="unitinfo-tier"></a>

<div class="api-signature" markdown="1">

```python
# Its tier, 1 to 6; 0 for a unit with none.
tier: int
```

</div>

<a id="unitinfo-role"></a>

<div class="api-signature" markdown="1">

```python
# The game's inforole field; empty when the game sets none.
role: str
```

</div>

<a id="unitinfo-unit_class"></a>

<div class="api-signature" markdown="1">

```python
# "fighter", "mercenary", "wave", "worker", "king" or "other".
unit_class: str
```

</div>

<a id="unitinfo-gold_cost"></a>

<div class="api-signature" markdown="1">

```python
# Gold to build or upgrade into it.
gold_cost: int
```

</div>

<a id="unitinfo-mythium_cost"></a>

<div class="api-signature" markdown="1">

```python
# Mythium to send it (a mercenary).
mythium_cost: int
```

</div>

<a id="unitinfo-food_cost"></a>

<div class="api-signature" markdown="1">

```python
# Food it takes.
food_cost: int
```

</div>

<a id="unitinfo-value"></a>

<div class="api-signature" markdown="1">

```python
# Its value with the upgrades that lead to it.
value: int
```

</div>

<a id="unitinfo-income"></a>

<div class="api-signature" markdown="1">

```python
# Income it gives when sent (a mercenary).
income: int
```

</div>

<a id="unitinfo-attack_type"></a>

<div class="api-signature" markdown="1">

```python
# Its attack type, such as atk_pierce.
attack_type: str
```

</div>

<a id="unitinfo-armor_type"></a>

<div class="api-signature" markdown="1">

```python
# Its armor type, such as arm_fortified.
armor_type: str
```

</div>

<a id="unitinfo-abilities"></a>

<div class="api-signature" markdown="1">

```python
# The ids of its abilities.
abilities: list[str]
```

</div>

<a id="unitinfo-evolves_to"></a>

<div class="api-signature" markdown="1">

```python
# The units this one upgrades into (a branch has several).
evolves_to: list[UnitInfo]  # read-only
```

</div>

<a id="unitinfo-evolves_from"></a>

<div class="api-signature" markdown="1">

```python
# The units that upgrade into this one.
evolves_from: list[UnitInfo]  # read-only
```

</div>

<a id="legioninfo-class"></a>

<div class="api-signature" markdown="1">

```python
# A legion (Element, Grove, ... Mastermind).
class LegionInfo
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#legioninfo-id"><b>id</b></a></code> | <code>str</code> | Its id, such as `element_legion_id`. |
| <code><a href="#legioninfo-name"><b>name</b></a></code> | <code>str</code> | Its name in the game. |
| <code><a href="#legioninfo-playable"><b>playable</b></a></code> | <code>bool</code> | Whether a player can pick it. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#legioninfo-fighters"><b>fighters</b></a>()</code> | <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | Every fighter of this legion, base units and upgrades. |

### Property documentation

<a id="legioninfo-id"></a>

<div class="api-signature" markdown="1">

```python
# Its id, such as element_legion_id.
id: str
```

</div>

<a id="legioninfo-name"></a>

<div class="api-signature" markdown="1">

```python
# Its name in the game.
name: str
```

</div>

<a id="legioninfo-playable"></a>

<div class="api-signature" markdown="1">

```python
# Whether a player can pick it.
playable: bool
```

</div>

### Method documentation

<a id="legioninfo-fighters"></a>

<div class="api-signature" markdown="1">

```python
# Every fighter of this legion, base units and upgrades.
def fighters() -> list[UnitInfo]
```

</div>

<a id="waveinfo-class"></a>

<div class="api-signature" markdown="1">

```python
# One of the waves: its number, name, unit type and count.
class WaveInfo
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#waveinfo-number"><b>number</b></a></code> | <code>int</code> | Its number, from 1. |
| <code><a href="#waveinfo-name"><b>name</b></a></code> | <code>str</code> | Its name in the game, such as `Crabs`. |
| <code><a href="#waveinfo-unit"><b>unit</b></a></code> | <code><a href="#unitinfo-class">UnitInfo</a> &#124; None</code> | The unit type it sends. |
| <code><a href="#waveinfo-count"><b>count</b></a></code> | <code>int</code> | How many units it sends a lane. |
| <code><a href="#waveinfo-recommended_value"><b>recommended_value</b></a></code> | <code>int</code> | The value the game recommends a player hold for it. |

### Property documentation

<a id="waveinfo-number"></a>

<div class="api-signature" markdown="1">

```python
# Its number, from 1.
number: int
```

</div>

<a id="waveinfo-name"></a>

<div class="api-signature" markdown="1">

```python
# Its name in the game, such as Crabs.
name: str
```

</div>

<a id="waveinfo-unit"></a>

<div class="api-signature" markdown="1">

```python
# The unit type it sends.
unit: UnitInfo | None
```

</div>

<a id="waveinfo-count"></a>

<div class="api-signature" markdown="1">

```python
# How many units it sends a lane.
count: int
```

</div>

<a id="waveinfo-recommended_value"></a>

<div class="api-signature" markdown="1">

```python
# The value the game recommends a player hold for it.
recommended_value: int
```

</div>

<a id="spellinfo-class"></a>

<div class="api-signature" markdown="1">

```python
# A legion spell, offered at wave 11.
class SpellInfo
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#spellinfo-id"><b>id</b></a></code> | <code>str</code> | Its id. |
| <code><a href="#spellinfo-name"><b>name</b></a></code> | <code>str</code> | Its name in the game. |
| <code><a href="#spellinfo-description"><b>description</b></a></code> | <code>str</code> | Its text in the game. |
| <code><a href="#spellinfo-category"><b>category</b></a></code> | <code>str</code> | Its category in the game's spell picker. |
| <code><a href="#spellinfo-ability"><b>ability</b></a></code> | <code>str</code> | The ability it puts on a fighter; empty for a spell put on none. |
| <code><a href="#spellinfo-targets_fighter"><b>targets_fighter</b></a></code> | <code>bool</code> | Whether it is put on one fighter. |

### Property documentation

<a id="spellinfo-id"></a>

<div class="api-signature" markdown="1">

```python
# Its id.
id: str
```

</div>

<a id="spellinfo-name"></a>

<div class="api-signature" markdown="1">

```python
# Its name in the game.
name: str
```

</div>

<a id="spellinfo-description"></a>

<div class="api-signature" markdown="1">

```python
# Its text in the game.
description: str
```

</div>

<a id="spellinfo-category"></a>

<div class="api-signature" markdown="1">

```python
# Its category in the game's spell picker.
category: str
```

</div>

<a id="spellinfo-ability"></a>

<div class="api-signature" markdown="1">

```python
# The ability it puts on a fighter; empty for a spell put on none.
ability: str
```

</div>

<a id="spellinfo-targets_fighter"></a>

<div class="api-signature" markdown="1">

```python
# Whether it is put on one fighter.
targets_fighter: bool
```

</div>

<a id="mastermindinfo-class"></a>

<div class="api-signature" markdown="1">

```python
# A Mastermind playstyle (Lock-In, Greed, Redraw, ...).
class MastermindInfo
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#mastermindinfo-id"><b>id</b></a></code> | <code>str</code> | Its id. |
| <code><a href="#mastermindinfo-name"><b>name</b></a></code> | <code>str</code> | Its name in the game. |
| <code><a href="#mastermindinfo-description"><b>description</b></a></code> | <code>str</code> | Its text in the game. |

### Property documentation

<a id="mastermindinfo-id"></a>

<div class="api-signature" markdown="1">

```python
# Its id.
id: str
```

</div>

<a id="mastermindinfo-name"></a>

<div class="api-signature" markdown="1">

```python
# Its name in the game.
name: str
```

</div>

<a id="mastermindinfo-description"></a>

<div class="api-signature" markdown="1">

```python
# Its text in the game.
description: str
```

</div>

<a id="kingupgradeinfo-class"></a>

<div class="api-signature" markdown="1">

```python
# One of the three king upgrades: attack, regen or spell.
class KingUpgradeInfo
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#kingupgradeinfo-id"><b>id</b></a></code> | <code>str</code> | `"attack"`, `"regen"` or `"spell"`. |
| <code><a href="#kingupgradeinfo-research"><b>research</b></a></code> | <code>str</code> | The game's research id for it. |
| <code><a href="#kingupgradeinfo-name"><b>name</b></a></code> | <code>str</code> | Its name in the game. |

### Property documentation

<a id="kingupgradeinfo-id"></a>

<div class="api-signature" markdown="1">

```python
# "attack", "regen" or "spell".
id: str
```

</div>

<a id="kingupgradeinfo-research"></a>

<div class="api-signature" markdown="1">

```python
# The game's research id for it.
research: str
```

</div>

<a id="kingupgradeinfo-name"></a>

<div class="api-signature" markdown="1">

```python
# Its name in the game.
name: str
```

</div>

---

[Previous: Game assets](API-Game-assets) | [Next: Game modes](API-Game-modes)
