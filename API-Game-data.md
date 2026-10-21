# Game data

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;data</code> |

The game's data: units, legions, waves, mercenaries, legion spells, masterminds, king upgrades.

## Classes

| Class | |
|---|---|
| <code><a href="#unitinfo-class"><b>UnitInfo</b></a></code> | A unit type: a fighter, a mercenary, a wave unit, a worker or a king. |
| <code><a href="#legioninfo-class"><b>LegionInfo</b></a></code> | A legion (Element, Grove, ... Mastermind). |
| <code><a href="#waveinfo-class"><b>WaveInfo</b></a></code> | One of the waves: its number, name, unit type and count. |
| <code><a href="#spellinfo-class"><b>SpellInfo</b></a></code> | A legion spell, offered at wave 11. |
| <code><a href="#mastermindinfo-class"><b>MastermindInfo</b></a></code> | A Mastermind playstyle (Lock-In, Greed, Redraw, ...). |
| <code><a href="#kingupgradeinfo-class"><b>KingUpgradeInfo</b></a></code> | One of the three king upgrades: `attack`, `regen` or `spell`. |

## Functions

| Returns | Function | |
|---|---|---|
| <code><a href="#unitinfo-class">UnitInfo</a> &#124; None</code> | <code><a href="#unit"><b>unit</b></a>(unit_type: str)</code> | The [UnitInfo](API-Game-data#unitinfo-class) of `unit_type` (an id such as `peewee_unit_id`), or None. |
| <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | <code><a href="#units"><b>units</b></a>(kind: str &#124; None = None, name: str &#124; None = None, legion: str &#124; None = None, tier: int &#124; None = None, role: str &#124; None = None, attack_type: str &#124; None = None, armor_type: str &#124; None = None, where: Callable[[<a href="#unitinfo-class">UnitInfo</a>], bool] &#124; None = None)</code> | Every unit type that matches each filter given. |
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

### unit

<pre><b>unit</b>(unit_type: str) -&gt; <a href="#unitinfo-class">UnitInfo</a> | None</pre>

The [UnitInfo](API-Game-data#unitinfo-class) of `unit_type` (an id such as `peewee_unit_id`), or None.

<a id="units"></a>

### units

<pre><b>units</b>(kind: str | None = None, name: str | None = None, legion: str | None = None, tier: int | None = None, role: str | None = None, attack_type: str | None = None, armor_type: str | None = None, where: Callable[[<a href="#unitinfo-class">UnitInfo</a>], bool] | None = None) -&gt; list[<a href="#unitinfo-class">UnitInfo</a>]</pre>

Every unit type that matches each filter given.

`kind` is a `unit_class` of [UnitInfo](API-Game-data#unitinfo-class); `name` matches a name or an id;
`legion` takes a legion id or name. Text filters ignore case. `where` is called with each unit type
that passed the others and keeps those it returns True for.

<a id="legion"></a>

### legion

<pre><b>legion</b>(legion_id: str) -&gt; <a href="#legioninfo-class">LegionInfo</a> | None</pre>

A [LegionInfo](API-Game-data#legioninfo-class) by id or name, or None.

<a id="legions"></a>

### legions

<pre><b>legions</b>() -&gt; list[<a href="#legioninfo-class">LegionInfo</a>]</pre>

Every legion.

<a id="waves"></a>

### waves

<pre><b>waves</b>() -&gt; list[<a href="#waveinfo-class">WaveInfo</a>]</pre>

Every wave, by number (the tables' template row, level 0, is left out).

<a id="wave"></a>

### wave

<pre><b>wave</b>(number: int) -&gt; <a href="#waveinfo-class">WaveInfo</a> | None</pre>

The [WaveInfo](API-Game-data#waveinfo-class) of wave `number`, or None.

<a id="mercenaries"></a>

### mercenaries

<pre><b>mercenaries</b>() -&gt; list[<a href="#unitinfo-class">UnitInfo</a>]</pre>

Every mercenary a player can send, cheapest first.

<a id="spell"></a>

### spell

<pre><b>spell</b>(spell_id: str) -&gt; <a href="#spellinfo-class">SpellInfo</a> | None</pre>

A [SpellInfo](API-Game-data#spellinfo-class) by id or name, or None.

<a id="spells"></a>

### spells

<pre><b>spells</b>() -&gt; list[<a href="#spellinfo-class">SpellInfo</a>]</pre>

Every legion spell.

<a id="mastermind"></a>

### mastermind

<pre><b>mastermind</b>(mastermind_id: str) -&gt; <a href="#mastermindinfo-class">MastermindInfo</a> | None</pre>

A [MastermindInfo](API-Game-data#mastermindinfo-class) by id or name, or None.

<a id="masterminds"></a>

### masterminds

<pre><b>masterminds</b>() -&gt; list[<a href="#mastermindinfo-class">MastermindInfo</a>]</pre>

Every Mastermind playstyle.

<a id="king_upgrades"></a>

### king_upgrades

<pre><b>king_upgrades</b>() -&gt; list[<a href="#kingupgradeinfo-class">KingUpgradeInfo</a>]</pre>

The three king upgrades.

<a id="unitinfo-class"></a>

## UnitInfo class

A unit type: a fighter, a mercenary, a wave unit, a worker or a king.

| Type | Property | |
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

#### id

<pre><b>id</b>: str</pre>

Its id, such as `peewee_unit_id`.

<a id="unitinfo-name"></a>

#### name

<pre><b>name</b>: str</pre>

Its name in the game, such as `Peewee`.

<a id="unitinfo-legion"></a>

#### legion

<pre><b>legion</b>: str</pre>

Its legion's id; empty for a unit of no legion.

<a id="unitinfo-tier"></a>

#### tier

<pre><b>tier</b>: int</pre>

Its tier, 1 to 6; 0 for a unit with none.

<a id="unitinfo-role"></a>

#### role

<pre><b>role</b>: str</pre>

The game's `inforole` field; empty when the game sets none.

<a id="unitinfo-unit_class"></a>

#### unit_class

<pre><b>unit_class</b>: str</pre>

`"fighter"`, `"mercenary"`, `"wave"`, `"worker"`, `"king"` or `"other"`.

<a id="unitinfo-gold_cost"></a>

#### gold_cost

<pre><b>gold_cost</b>: int</pre>

Gold to build or upgrade into it.

<a id="unitinfo-mythium_cost"></a>

#### mythium_cost

<pre><b>mythium_cost</b>: int</pre>

Mythium to send it (a mercenary).

<a id="unitinfo-food_cost"></a>

#### food_cost

<pre><b>food_cost</b>: int</pre>

Food it takes.

<a id="unitinfo-value"></a>

#### value

<pre><b>value</b>: int</pre>

Its value with the upgrades that lead to it.

<a id="unitinfo-income"></a>

#### income

<pre><b>income</b>: int</pre>

Income it gives when sent (a mercenary).

<a id="unitinfo-attack_type"></a>

#### attack_type

<pre><b>attack_type</b>: str</pre>

Its attack type, such as `atk_pierce`.

<a id="unitinfo-armor_type"></a>

#### armor_type

<pre><b>armor_type</b>: str</pre>

Its armor type, such as `arm_fortified`.

<a id="unitinfo-abilities"></a>

#### abilities

<pre><b>abilities</b>: list[str]</pre>

The ids of its abilities.

<a id="unitinfo-evolves_to"></a>

#### evolves_to

<pre><b>evolves_to</b>: list[<a href="#unitinfo-class">UnitInfo</a>] [read-only]</pre>

The units this one upgrades into (a branch has several).

<a id="unitinfo-evolves_from"></a>

#### evolves_from

<pre><b>evolves_from</b>: list[<a href="#unitinfo-class">UnitInfo</a>] [read-only]</pre>

The units that upgrade into this one.

<a id="legioninfo-class"></a>

## LegionInfo class

A legion (Element, Grove, ... Mastermind).

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#legioninfo-id"><b>id</b></a></code> | Its id, such as `element_legion_id`. |
| <code>str</code> | <code><a href="#legioninfo-name"><b>name</b></a></code> | Its name in the game. |
| <code>bool</code> | <code><a href="#legioninfo-playable"><b>playable</b></a></code> | Whether a player can pick it. |

| Returns | Method | |
|---|---|---|
| <code>list[<a href="#unitinfo-class">UnitInfo</a>]</code> | <code><a href="#legioninfo-fighters"><b>fighters</b></a>()</code> | Every fighter of this legion, base units and upgrades. |

### Property documentation

<a id="legioninfo-id"></a>

#### id

<pre><b>id</b>: str</pre>

Its id, such as `element_legion_id`.

<a id="legioninfo-name"></a>

#### name

<pre><b>name</b>: str</pre>

Its name in the game.

<a id="legioninfo-playable"></a>

#### playable

<pre><b>playable</b>: bool</pre>

Whether a player can pick it.

### Method documentation

<a id="legioninfo-fighters"></a>

#### fighters

<pre><b>fighters</b>() -&gt; list[<a href="#unitinfo-class">UnitInfo</a>]</pre>

Every fighter of this legion, base units and upgrades.

<a id="waveinfo-class"></a>

## WaveInfo class

One of the waves: its number, name, unit type and count.

| Type | Property | |
|---|---|---|
| <code>int</code> | <code><a href="#waveinfo-number"><b>number</b></a></code> | Its number, from 1. |
| <code>str</code> | <code><a href="#waveinfo-name"><b>name</b></a></code> | Its name in the game, such as `Crabs`. |
| <code><a href="#unitinfo-class">UnitInfo</a> &#124; None</code> | <code><a href="#waveinfo-unit"><b>unit</b></a></code> | The unit type it sends. |
| <code>int</code> | <code><a href="#waveinfo-count"><b>count</b></a></code> | How many units it sends a lane. |
| <code>int</code> | <code><a href="#waveinfo-recommended_value"><b>recommended_value</b></a></code> | The value the game recommends a player hold for it. |

### Property documentation

<a id="waveinfo-number"></a>

#### number

<pre><b>number</b>: int</pre>

Its number, from 1.

<a id="waveinfo-name"></a>

#### name

<pre><b>name</b>: str</pre>

Its name in the game, such as `Crabs`.

<a id="waveinfo-unit"></a>

#### unit

<pre><b>unit</b>: <a href="#unitinfo-class">UnitInfo</a> | None</pre>

The unit type it sends.

<a id="waveinfo-count"></a>

#### count

<pre><b>count</b>: int</pre>

How many units it sends a lane.

<a id="waveinfo-recommended_value"></a>

#### recommended_value

<pre><b>recommended_value</b>: int</pre>

The value the game recommends a player hold for it.

<a id="spellinfo-class"></a>

## SpellInfo class

A legion spell, offered at wave 11.

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#spellinfo-id"><b>id</b></a></code> | Its id. |
| <code>str</code> | <code><a href="#spellinfo-name"><b>name</b></a></code> | Its name in the game. |
| <code>str</code> | <code><a href="#spellinfo-description"><b>description</b></a></code> | Its text in the game. |
| <code>str</code> | <code><a href="#spellinfo-category"><b>category</b></a></code> | Its category in the game's spell picker. |
| <code>str</code> | <code><a href="#spellinfo-ability"><b>ability</b></a></code> | The ability it puts on a fighter; empty for a spell put on none. |
| <code>bool</code> | <code><a href="#spellinfo-targets_fighter"><b>targets_fighter</b></a></code> | Whether it is put on one fighter. |

### Property documentation

<a id="spellinfo-id"></a>

#### id

<pre><b>id</b>: str</pre>

Its id.

<a id="spellinfo-name"></a>

#### name

<pre><b>name</b>: str</pre>

Its name in the game.

<a id="spellinfo-description"></a>

#### description

<pre><b>description</b>: str</pre>

Its text in the game.

<a id="spellinfo-category"></a>

#### category

<pre><b>category</b>: str</pre>

Its category in the game's spell picker.

<a id="spellinfo-ability"></a>

#### ability

<pre><b>ability</b>: str</pre>

The ability it puts on a fighter; empty for a spell put on none.

<a id="spellinfo-targets_fighter"></a>

#### targets_fighter

<pre><b>targets_fighter</b>: bool</pre>

Whether it is put on one fighter.

<a id="mastermindinfo-class"></a>

## MastermindInfo class

A Mastermind playstyle (Lock-In, Greed, Redraw, ...).

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#mastermindinfo-id"><b>id</b></a></code> | Its id. |
| <code>str</code> | <code><a href="#mastermindinfo-name"><b>name</b></a></code> | Its name in the game. |
| <code>str</code> | <code><a href="#mastermindinfo-description"><b>description</b></a></code> | Its text in the game. |

### Property documentation

<a id="mastermindinfo-id"></a>

#### id

<pre><b>id</b>: str</pre>

Its id.

<a id="mastermindinfo-name"></a>

#### name

<pre><b>name</b>: str</pre>

Its name in the game.

<a id="mastermindinfo-description"></a>

#### description

<pre><b>description</b>: str</pre>

Its text in the game.

<a id="kingupgradeinfo-class"></a>

## KingUpgradeInfo class

One of the three king upgrades: `attack`, `regen` or `spell`.

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#kingupgradeinfo-id"><b>id</b></a></code> | `"attack"`, `"regen"` or `"spell"`. |
| <code>str</code> | <code><a href="#kingupgradeinfo-research"><b>research</b></a></code> | The game's research id for it. |
| <code>str</code> | <code><a href="#kingupgradeinfo-name"><b>name</b></a></code> | Its name in the game. |

### Property documentation

<a id="kingupgradeinfo-id"></a>

#### id

<pre><b>id</b>: str</pre>

`"attack"`, `"regen"` or `"spell"`.

<a id="kingupgradeinfo-research"></a>

#### research

<pre><b>research</b>: str</pre>

The game's research id for it.

<a id="kingupgradeinfo-name"></a>

#### name

<pre><b>name</b>: str</pre>

Its name in the game.

---

[Previous: Game assets](API-Game-assets) | [Next: Game modes](API-Game-modes)
