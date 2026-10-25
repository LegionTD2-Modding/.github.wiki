# Game data

```python
from proleak import data
```

The game's data: units, legions, waves, mercenaries, legion spells, masterminds, king upgrades.

Values come from the game's own data tables, so they follow balance patches. Records are cached
for the session. Before the game has loaded its tables (early in the main menu) lookups return
None or empty lists.

[Classes](#classes) | [Functions](#functions)

## Classes

| Class | Description |
|---|---|
| <code><a href="#unitinfo-class"><b>UnitInfo</b></a></code> | A unit type: a fighter, a mercenary, a wave unit, a worker or a king. |
| <code><a href="#legioninfo-class"><b>LegionInfo</b></a></code> | A legion (Element, Grove, ... Mastermind). |
| <code><a href="#waveinfo-class"><b>WaveInfo</b></a></code> | One of the waves: its number, name, unit type and count. |
| <code><a href="#spellinfo-class"><b>SpellInfo</b></a></code> | A legion spell, offered at wave 11. |
| <code><a href="#mastermindinfo-class"><b>MastermindInfo</b></a></code> | A Mastermind playstyle (Lock-In, Greed, Redraw, ...). |
| <code><a href="#kingupgradeinfo-class"><b>KingUpgradeInfo</b></a></code> | One of the three king upgrades: `attack`, `regen` or `spell`. |

<a id="unitinfo-class"></a>

<div class="api-signature" markdown="1">

```python
# A unit type: a fighter, a mercenary, a wave unit, a worker or a king.
class UnitInfo
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import data

peewee = data.unit("peewee_unit_id")
upgrades = [u.name for u in peewee.evolves_to]
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="unitinfo-id"></a><code><b>id</b></code> | <code>str</code> | Its id, such as `peewee_unit_id`. |
| <a id="unitinfo-name"></a><code><b>name</b></code> | <code>str</code> | Its name in the game, such as `Peewee`. |
| <a id="unitinfo-legion"></a><code><b>legion</b></code> | <code>str</code> | Its legion's id; empty for a unit of no legion. |
| <a id="unitinfo-tier"></a><code><b>tier</b></code> | <code>int</code> | Its tier, 1 to 6; 0 for a unit with none. |
| <a id="unitinfo-role"></a><code><b>role</b></code> | <code>str</code> | The game's `inforole` field; empty when the game sets none. |
| <a id="unitinfo-unit_class"></a><code><b>unit_class</b></code> | <code>str</code> | `"fighter"`, `"mercenary"`, `"wave"`, `"worker"`, `"king"` or `"other"`. |
| <a id="unitinfo-gold_cost"></a><code><b>gold_cost</b></code> | <code>int</code> | Gold to build or upgrade into it. |
| <a id="unitinfo-mythium_cost"></a><code><b>mythium_cost</b></code> | <code>int</code> | Mythium to send it (a mercenary). |
| <a id="unitinfo-food_cost"></a><code><b>food_cost</b></code> | <code>int</code> | Food it takes. |
| <a id="unitinfo-value"></a><code><b>value</b></code> | <code>int</code> | Its value with the upgrades that lead to it. |
| <a id="unitinfo-income"></a><code><b>income</b></code> | <code>int</code> | Income it gives when sent (a mercenary). |
| <a id="unitinfo-attack_type"></a><code><b>attack_type</b></code> | <code>str</code> | Its attack type, such as `atk_pierce`. |
| <a id="unitinfo-armor_type"></a><code><b>armor_type</b></code> | <code>str</code> | Its armor type, such as `arm_fortified`. |
| <a id="unitinfo-abilities"></a><code><b>abilities</b></code> | <code>list[str]</code> | The ids of its abilities. |
| <a id="unitinfo-evolves_to"></a><code><b>evolves_to</b></code> <sub>read-only</sub> | <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | The units this one upgrades into (a branch has several). |
| <a id="unitinfo-evolves_from"></a><code><b>evolves_from</b></code> <sub>read-only</sub> | <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | The units that upgrade into this one. |

<a id="legioninfo-class"></a>

<div class="api-signature" markdown="1">

```python
# A legion (Element, Grove, ... Mastermind).
class LegionInfo
```

</div>

| Property | Type | Description |
|---|---|---|
| <a id="legioninfo-id"></a><code><b>id</b></code> | <code>str</code> | Its id, such as `element_legion_id`. |
| <a id="legioninfo-name"></a><code><b>name</b></code> | <code>str</code> | Its name in the game. |
| <a id="legioninfo-playable"></a><code><b>playable</b></code> | <code>bool</code> | Whether a player can pick it. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#legioninfo-fighters"><b>fighters</b></a>()</code> | <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | Every fighter of this legion, base units and upgrades. |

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
| <a id="waveinfo-number"></a><code><b>number</b></code> | <code>int</code> | Its number, from 1. |
| <a id="waveinfo-name"></a><code><b>name</b></code> | <code>str</code> | Its name in the game, such as `Crabs`. |
| <a id="waveinfo-unit"></a><code><b>unit</b></code> | <code><a href="#unitinfo-class">UnitInfo</a> &#124; None</code> | The unit type it sends. |
| <a id="waveinfo-count"></a><code><b>count</b></code> | <code>int</code> | How many units it sends a lane. |
| <a id="waveinfo-recommended_value"></a><code><b>recommended_value</b></code> | <code>int</code> | The value the game recommends a player hold for it. |

<a id="spellinfo-class"></a>

<div class="api-signature" markdown="1">

```python
# A legion spell, offered at wave 11.
class SpellInfo
```

</div>

| Property | Type | Description |
|---|---|---|
| <a id="spellinfo-id"></a><code><b>id</b></code> | <code>str</code> | Its id. |
| <a id="spellinfo-name"></a><code><b>name</b></code> | <code>str</code> | Its name in the game. |
| <a id="spellinfo-description"></a><code><b>description</b></code> | <code>str</code> | Its text in the game. |
| <a id="spellinfo-category"></a><code><b>category</b></code> | <code>str</code> | Its category in the game's spell picker. |
| <a id="spellinfo-ability"></a><code><b>ability</b></code> | <code>str</code> | The ability it puts on a fighter; empty for a spell put on none. |
| <a id="spellinfo-targets_fighter"></a><code><b>targets_fighter</b></code> | <code>bool</code> | Whether it is put on one fighter. |

<a id="mastermindinfo-class"></a>

<div class="api-signature" markdown="1">

```python
# A Mastermind playstyle (Lock-In, Greed, Redraw, ...).
class MastermindInfo
```

</div>

| Property | Type | Description |
|---|---|---|
| <a id="mastermindinfo-id"></a><code><b>id</b></code> | <code>str</code> | Its id. |
| <a id="mastermindinfo-name"></a><code><b>name</b></code> | <code>str</code> | Its name in the game. |
| <a id="mastermindinfo-description"></a><code><b>description</b></code> | <code>str</code> | Its text in the game. |

<a id="kingupgradeinfo-class"></a>

<div class="api-signature" markdown="1">

```python
# One of the three king upgrades: attack, regen or spell.
class KingUpgradeInfo
```

</div>

| Property | Type | Description |
|---|---|---|
| <a id="kingupgradeinfo-id"></a><code><b>id</b></code> | <code>str</code> | `"attack"`, `"regen"` or `"spell"`. |
| <a id="kingupgradeinfo-research"></a><code><b>research</b></code> | <code>str</code> | The game's research id for it. |
| <a id="kingupgradeinfo-name"></a><code><b>name</b></code> | <code>str</code> | Its name in the game. |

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

<a id="unit"></a>

<div class="api-signature" markdown="1">

```python
# The UnitInfo of unit_type, or None.
def unit(unit_type: str) -> UnitInfo | None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit_type</code> | <code>str</code> | required | The unit type id, such as `peewee_unit_id`. |

```python
from proleak import data, log, on

@on("unit.built")
def cost(ev):
    info = data.unit(ev.type)           # ev.info gives the same
    log.info(f"{info.name}: {info.gold_cost} gold, tier {info.tier}")
```

</details>

---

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
<summary><em>Details</em></summary>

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

```python
from proleak import data

tanks = data.units(kind="fighter", armor_type="arm_fortified", tier=1)
cheap = data.units(kind="fighter", where=lambda u: 0 < u.gold_cost <= 50)
```

</details>

---

<a id="legion"></a>

<div class="api-signature" markdown="1">

```python
# A LegionInfo by id or name, or None.
def legion(legion_id: str) -> LegionInfo | None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>legion_id</code> | <code>str</code> | required | The legion's id (`element_legion_id`) or its name, which ignores case. |

```python
from proleak import data

element = data.legion("Element")
tier_one = [u.name for u in element.fighters() if u.tier == 1]
```

</details>

---

<a id="legions"></a>

<div class="api-signature" markdown="1">

```python
# Every legion.
def legions() -> list[LegionInfo]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import data

playable = [legion.name for legion in data.legions() if legion.playable]
```

</details>

---

<a id="waves"></a>

<div class="api-signature" markdown="1">

```python
# Every wave, by number (the tables' template row, level 0, is left out).
def waves() -> list[WaveInfo]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import data, log, world

for w in data.waves()[world.wave:world.wave + 3]:
    log.info(f"{w.number}: {w.name}, {w.count} x {w.unit.name}")
```

</details>

---

<a id="wave"></a>

<div class="api-signature" markdown="1">

```python
# The WaveInfo of wave number, or None.
def wave(number: int) -> WaveInfo | None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>number</code> | <code>int</code> | required | The wave's number, from 1. |

```python
from proleak import data, on, ui

@on("wave.ended")
def next_up(ev):
    upcoming = data.wave(ev.wave + 1)
    if upcoming is not None:
        ui.toast(f"Next: {upcoming.name}, value {upcoming.recommended_value}")
```

</details>

---

<a id="mercenaries"></a>

<div class="api-signature" markdown="1">

```python
# Every mercenary a player can send, cheapest first.
def mercenaries() -> list[UnitInfo]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import chat, data, world

@chat.command("mercs")
def mercs(cmd):
    you = world.player()
    if you is not None:
        cmd.reply(", ".join(m.name for m in data.mercenaries() if m.mythium_cost <= you.mythium))
```

</details>

---

<a id="spell"></a>

<div class="api-signature" markdown="1">

```python
# A SpellInfo by id or name, or None.
def spell(spell_id: str) -> SpellInfo | None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>spell_id</code> | <code>str</code> | required | The legion spell's id or its name, which ignores case. |

```python
from proleak import chat, data

@chat.command("spell")                  # !spell <name>
def spell(cmd):
    info = data.spell(cmd.raw)
    cmd.reply(info.description if info else "no such spell")
```

</details>

---

<a id="spells"></a>

<div class="api-signature" markdown="1">

```python
# Every legion spell.
def spells() -> list[SpellInfo]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import data

on_a_fighter = [s.name for s in data.spells() if s.targets_fighter]
```

</details>

---

<a id="mastermind"></a>

<div class="api-signature" markdown="1">

```python
# A MastermindInfo by id or name, or None.
def mastermind(mastermind_id: str) -> MastermindInfo | None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>mastermind_id</code> | <code>str</code> | required | The mastermind's id or its name, which ignores case. |

```python
from proleak import chat, data

@chat.command("mm")                     # !mm <name>
def mastermind(cmd):
    info = data.mastermind(cmd.raw)
    cmd.reply(info.description if info else "no such playstyle")
```

</details>

---

<a id="masterminds"></a>

<div class="api-signature" markdown="1">

```python
# Every Mastermind playstyle.
def masterminds() -> list[MastermindInfo]
```

</div>

---

<a id="king_upgrades"></a>

<div class="api-signature" markdown="1">

```python
# The three king upgrades.
def king_upgrades() -> list[KingUpgradeInfo]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import data

research = {k.id: k.research for k in data.king_upgrades()}
# {"attack": "king_attack_research_id", "regen": ..., "spell": ...}
```

</details>

---

[Previous: Game assets](API-Game-assets) | [Next: Game modes](API-Game-modes)
