# World

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;world</code> |

The game world as live objects: players, teams, units and areas. Read-only. Main thread only.

## Classes

| Class | |
|---|---|
| <code><a href="#area-class"><b>Area</b></a></code> | A rectangle of the map, such as a player's lane. |
| <code><a href="#unit-class"><b>Unit</b></a></code> | One unit on the map. |
| <code><a href="#player-class"><b>Player</b></a></code> | A player in the game. |
| <code><a href="#team-class"><b>Team</b></a></code> | A team: its players and its king. |

## Functions

| Returns | Function | |
|---|---|---|
| <code>list[<a href="#player-class">Player</a>]</code> | <code><a href="#players"><b>players</b></a>()</code> | Every playing player. |
| <code><a href="#player-class">Player</a> &#124; None</code> | <code><a href="#player"><b>player</b></a>(slot: int &#124; None = ...)</code> | The [Player](API-World#player-class) in `slot`, or None. |
| <code>list[<a href="#team-class">Team</a>]</code> | <code><a href="#teams"><b>teams</b></a>()</code> | Every team. |
| <code><a href="#unit-class">Unit</a> &#124; None</code> | <code><a href="#unit"><b>unit</b></a>(unit_id: int)</code> | The [Unit](API-World#unit-class) with this id now, or None. |
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#units"><b>units</b></a>(kind: str &#124; None = None, type: str &#124; None = None, name: str &#124; None = None, legion: str &#124; None = None, tier: int &#124; None = None, role: str &#124; None = None, spell: str &#124; None = None, buff: str &#124; None = None, attack_type: str &#124; None = None, armor_type: str &#124; None = None, owner: <a href="#player-class">Player</a> &#124; int &#124; None = None, wave: bool &#124; None = None, near: tuple[float, float, float] &#124; None = None, where: Callable[[<a href="#unit-class">Unit</a>], bool] &#124; None = None)</code> | Every unit matching the filters. |

## Values

| Type | Value | |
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

### players

<pre><b>players</b>() -&gt; list[<a href="#player-class">Player</a>]</pre>

Every playing player.

<a id="player"></a>

### player

<pre><b>player</b>(slot: int | None = ...) -&gt; <a href="#player-class">Player</a> | None</pre>

The [Player](API-World#player-class) in `slot`, or None.

Without a slot, the player this client controls (None outside a game).

<a id="teams"></a>

### teams

<pre><b>teams</b>() -&gt; list[<a href="#team-class">Team</a>]</pre>

Every team.

<a id="unit"></a>

### unit

<pre><b>unit</b>(unit_id: int) -&gt; <a href="#unit-class">Unit</a> | None</pre>

The [Unit](API-World#unit-class) with this id now, or None.

<a id="units"></a>

### units

<pre><b>units</b>(kind: str | None = None, type: str | None = None, name: str | None = None, legion: str | None = None, tier: int | None = None, role: str | None = None, spell: str | None = None, buff: str | None = None, attack_type: str | None = None, armor_type: str | None = None, owner: <a href="#player-class">Player</a> | int | None = None, wave: bool | None = None, near: tuple[float, float, float] | None = None, where: Callable[[<a href="#unit-class">Unit</a>], bool] | None = None) -&gt; list[<a href="#unit-class">Unit</a>]</pre>

Every unit matching the filters.

`owner` takes a [Player](API-World#player-class) or a slot; `wave=True` keeps this wave's units (as `kind="wave"`);
<code>near=(x,&nbsp;z,&nbsp;radius)</code>; `where` any predicate. Name-like filters ignore case and take the
display name or the id.

## Value documentation

<a id="wave"></a>

### wave

<pre><b>wave</b>: int [read-only]</pre>

The wave being played or built for; 0 outside a game.

<a id="phase"></a>

### phase

<pre><b>phase</b>: str [read-only]</pre>

`"build"` or `"fight"`; `"none"` outside a game.

<a id="wave_info"></a>

### wave_info

<pre><b>wave_info</b>: <a href="API-Game-data#waveinfo-class">WaveInfo</a> | None [read-only]</pre>

The [WaveInfo](API-Game-data#waveinfo-class) of `wave`, or None.

<a id="area-class"></a>

## Area class

A rectangle of the map, such as a player's lane.

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#area-name"><b>name</b></a></code> | Its name, such as <code>lane&nbsp;1</code>. |
| <code><a href="#player-class">Player</a> &#124; None</code> | <code><a href="#area-owner"><b>owner</b></a></code> | The player it belongs to, or None. |

| Returns | Method | |
|---|---|---|
| <code>bool</code> | <code><a href="#area-contains"><b>contains</b></a>(x: float, z: float)</code> | True when map point <code>(x,&nbsp;z)</code> is inside. |
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#area-units"><b>units</b></a>(**filters)</code> | The units standing in this area; `filters` are those of [units](API-World#units). |

### Property documentation

<a id="area-name"></a>

#### name

<pre><b>name</b>: str</pre>

Its name, such as <code>lane&nbsp;1</code>.

<a id="area-owner"></a>

#### owner

<pre><b>owner</b>: <a href="#player-class">Player</a> | None</pre>

The player it belongs to, or None.

### Method documentation

<a id="area-contains"></a>

#### contains

<pre><b>contains</b>(x: float, z: float) -&gt; bool</pre>

True when map point <code>(x,&nbsp;z)</code> is inside.

<a id="area-units"></a>

#### units

<pre><b>units</b>(**filters) -&gt; list[<a href="#unit-class">Unit</a>]</pre>

The units standing in this area; `filters` are those of [units](API-World#units).

<a id="unit-class"></a>

## Unit class

One unit on the map. Members read this frame's values.

| Type | Property | |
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

#### id

<pre><b>id</b>: int</pre>

Its id; a new unit may take it once this one is gone.

<a id="unit-valid"></a>

#### valid

<pre><b>valid</b>: bool [read-only]</pre>

False once the unit died or a new unit took its id.

<a id="unit-type"></a>

#### type

<pre><b>type</b>: str [read-only]</pre>

The unit type id, for example `peewee_unit_id`.

<a id="unit-kind"></a>

#### kind

<pre><b>kind</b>: str [read-only]</pre>

`fighter`, `wave_fighter`, `worker`, `king`, `mercenary`, `wave` or `other`.

<a id="unit-info"></a>

#### info

<pre><b>info</b>: <a href="API-Game-data#unitinfo-class">UnitInfo</a> | None [read-only]</pre>

The [UnitInfo](API-Game-data#unitinfo-class) of the unit's type.

<a id="unit-name"></a>

#### name

<pre><b>name</b>: str [read-only]</pre>

Display name, for example `Peewee`.

<a id="unit-legion"></a>

#### legion

<pre><b>legion</b>: str [read-only]</pre>

Legion name, for example `Element` (empty for units without one).

<a id="unit-tier"></a>

#### tier

<pre><b>tier</b>: int [read-only]</pre>

Fighter tier, 1 to 6; 0 for a unit with none.

<a id="unit-role"></a>

#### role

<pre><b>role</b>: str [read-only]</pre>

The game's `inforole` field of its type; empty when the game sets none.

<a id="unit-attack_type"></a>

#### attack_type

<pre><b>attack_type</b>: str [read-only]</pre>

Attack type, such as `atk_magic`.

<a id="unit-armor_type"></a>

#### armor_type

<pre><b>armor_type</b>: str [read-only]</pre>

Armor type, such as `arm_heavy`.

<a id="unit-evolves_to"></a>

#### evolves_to

<pre><b>evolves_to</b>: list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>] [read-only]</pre>

The unit types this unit can upgrade into.

<a id="unit-owner"></a>

#### owner

<pre><b>owner</b>: <a href="#player-class">Player</a> | None [read-only]</pre>

The owning [Player](API-World#player-class), or None for units no player owns (wave units, kings).

<a id="unit-hp"></a>

#### hp

<pre><b>hp</b>: float [read-only]</pre>

Health now.

<a id="unit-max_hp"></a>

#### max_hp

<pre><b>max_hp</b>: float [read-only]</pre>

Maximum health.

<a id="unit-mana"></a>

#### mana

<pre><b>mana</b>: float [read-only]</pre>

Mana now.

<a id="unit-max_mana"></a>

#### max_mana

<pre><b>max_mana</b>: float [read-only]</pre>

Maximum mana.

<a id="unit-x"></a>

#### x

<pre><b>x</b>: float [read-only]</pre>

Map x position.

<a id="unit-z"></a>

#### z

<pre><b>z</b>: float [read-only]</pre>

Map z position.

<a id="unit-alive"></a>

#### alive

<pre><b>alive</b>: bool [read-only]</pre>

True while the unit is alive.

<a id="unit-hidden"></a>

#### hidden

<pre><b>hidden</b>: bool [read-only]</pre>

True for a placed fighter the game hides while its wave fighter fights.

<a id="unit-upgrades"></a>

#### upgrades

<pre><b>upgrades</b>: list[str] [read-only]</pre>

Upgrade ids bought for this unit.

<a id="unit-researches"></a>

#### researches

<pre><b>researches</b>: list[str] [read-only]</pre>

Research ids that apply to this unit.

<a id="unit-abilities"></a>

#### abilities

<pre><b>abilities</b>: list[str] [read-only]</pre>

Extra abilities on the unit, such as the one a legion spell grants.

<a id="unit-buffs"></a>

#### buffs

<pre><b>buffs</b>: dict[str, int] [read-only]</pre>

<code>{buff&#95;type:&nbsp;stacks}</code> on the unit now.

<a id="unit-spell"></a>

#### spell

<pre><b>spell</b>: <a href="API-Game-data#spellinfo-class">SpellInfo</a> | None [read-only]</pre>

The [SpellInfo](API-Game-data#spellinfo-class) of the legion spell placed on this fighter, or None.

<a id="unit-target"></a>

#### target

<pre><b>target</b>: <a href="#unit-class">Unit</a> | None [read-only]</pre>

The unit this one attacks, or None.

<a id="unit-targeted_by"></a>

#### targeted_by

<pre><b>targeted_by</b>: list[<a href="#unit-class">Unit</a>] [read-only]</pre>

The units attacking this one.

<a id="unit-placed"></a>

#### placed

<pre><b>placed</b>: <a href="#unit-class">Unit</a> | None [read-only]</pre>

For a wave fighter, the placed fighter it fights for; else None.

<a id="unit-wave_fighter"></a>

#### wave_fighter

<pre><b>wave_fighter</b>: <a href="#unit-class">Unit</a> | None [read-only]</pre>

For a placed fighter, the unit that fights for it during a wave; else None.

<a id="unit-area"></a>

#### area

<pre><b>area</b>: <a href="#area-class">Area</a> | None [read-only]</pre>

The lane the unit stands in, or None.

<a id="player-class"></a>

## Player class

A player in the game. Members read this frame's values.

| Type | Property | |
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

| Returns | Method | |
|---|---|---|
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#player-units"><b>units</b></a>(**filters)</code> | The player's units; `filters` are those of [units](API-World#units). |
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#player-fighters"><b>fighters</b></a>(**filters)</code> | The player's placed fighters. |
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#player-workers_units"><b>workers_units</b></a>()</code> | The player's worker units. |
| <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | <code><a href="#player-mercenaries_sent"><b>mercenaries_sent</b></a>(wave: int &#124; None = None)</code> | The types of the mercenaries this player sent, in one wave or in every wave. |
| <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | <code><a href="#player-mercenaries_received"><b>mercenaries_received</b></a>(wave: int &#124; None = None)</code> | The types of the mercenaries sent at this player, in one wave or in every wave. |
| <code>float</code> | <code><a href="#player-leaked"><b>leaked</b></a>(wave: int &#124; None = None)</code> | Leaked percent for a wave (the current one by default). |
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#player-selected"><b>selected</b></a>()</code> | The units this player has selected; empty for other players (the game keeps only yours). |

### Property documentation

<a id="player-slot"></a>

#### slot

<pre><b>slot</b>: int</pre>

Its slot, 1 to 8.

<a id="player-name"></a>

#### name

<pre><b>name</b>: str [read-only]</pre>

Display name.

<a id="player-is_local"></a>

#### is_local

<pre><b>is_local</b>: bool [read-only]</pre>

True for the player this client controls.

<a id="player-team"></a>

#### team

<pre><b>team</b>: <a href="#team-class">Team</a> | None [read-only]</pre>

The player's [Team](API-World#team-class).

<a id="player-teammates"></a>

#### teammates

<pre><b>teammates</b>: list[<a href="#player-class">Player</a>] [read-only]</pre>

The other players of the team.

<a id="player-attacking"></a>

#### attacking

<pre><b>attacking</b>: <a href="#player-class">Player</a> | None [read-only]</pre>

The player this one sends to.

<a id="player-defending"></a>

#### defending

<pre><b>defending</b>: <a href="#player-class">Player</a> | None [read-only]</pre>

The player sending to this one.

<a id="player-gold"></a>

#### gold

<pre><b>gold</b>: int [read-only]</pre>

Gold now.

<a id="player-mythium"></a>

#### mythium

<pre><b>mythium</b>: int [read-only]</pre>

Mythium now.

<a id="player-income"></a>

#### income

<pre><b>income</b>: int [read-only]</pre>

Income.

<a id="player-workers"></a>

#### workers

<pre><b>workers</b>: float [read-only]</pre>

Worker count (fractional while one trains).

<a id="player-food"></a>

#### food

<pre><b>food</b>: int [read-only]</pre>

Food used.

<a id="player-food_cap"></a>

#### food_cap

<pre><b>food_cap</b>: int [read-only]</pre>

Food available.

<a id="player-value"></a>

#### value

<pre><b>value</b>: int [read-only]</pre>

Fighter value.

<a id="player-connected"></a>

#### connected

<pre><b>connected</b>: bool [read-only]</pre>

True while connected.

<a id="player-afk"></a>

#### afk

<pre><b>afk</b>: bool [read-only]</pre>

True when marked away from keyboard.

<a id="player-legion"></a>

#### legion

<pre><b>legion</b>: <a href="API-Game-data#legioninfo-class">LegionInfo</a> | None [read-only]</pre>

The [LegionInfo](API-Game-data#legioninfo-class) of the chosen legion, or None.

<a id="player-mastermind"></a>

#### mastermind

<pre><b>mastermind</b>: <a href="API-Game-data#mastermindinfo-class">MastermindInfo</a> | None [read-only]</pre>

The [MastermindInfo](API-Game-data#mastermindinfo-class) of the playstyle, or None.

<a id="player-spell"></a>

#### spell

<pre><b>spell</b>: <a href="API-Game-data#spellinfo-class">SpellInfo</a> | None [read-only]</pre>

The [SpellInfo](API-Game-data#spellinfo-class) of the chosen legion spell, or None.

<a id="player-rolls"></a>

#### rolls

<pre><b>rolls</b>: list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>] [read-only]</pre>

The fighters this player can build (a Mastermind roll).

<a id="player-king_upgrades"></a>

#### king_upgrades

<pre><b>king_upgrades</b>: dict[str, int] [read-only]</pre>

<code>{"attack":&nbsp;n,&nbsp;"regen":&nbsp;n,&nbsp;"spell":&nbsp;n}</code> levels bought.

<a id="player-lane"></a>

#### lane

<pre><b>lane</b>: <a href="#area-class">Area</a> [read-only]</pre>

The player's lane as an [Area](API-World#area-class).

### Method documentation

<a id="player-units"></a>

#### units

<pre><b>units</b>(**filters) -&gt; list[<a href="#unit-class">Unit</a>]</pre>

The player's units; `filters` are those of [units](API-World#units).

<a id="player-fighters"></a>

#### fighters

<pre><b>fighters</b>(**filters) -&gt; list[<a href="#unit-class">Unit</a>]</pre>

The player's placed fighters.

<a id="player-workers_units"></a>

#### workers_units

<pre><b>workers_units</b>() -&gt; list[<a href="#unit-class">Unit</a>]</pre>

The player's worker units.

<a id="player-mercenaries_sent"></a>

#### mercenaries_sent

<pre><b>mercenaries_sent</b>(wave: int | None = None) -&gt; list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</pre>

The types of the mercenaries this player sent, in one wave or in every wave.

<a id="player-mercenaries_received"></a>

#### mercenaries_received

<pre><b>mercenaries_received</b>(wave: int | None = None) -&gt; list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</pre>

The types of the mercenaries sent at this player, in one wave or in every wave.

<a id="player-leaked"></a>

#### leaked

<pre><b>leaked</b>(wave: int | None = None) -&gt; float</pre>

Leaked percent for a wave (the current one by default).

<a id="player-selected"></a>

#### selected

<pre><b>selected</b>() -&gt; list[<a href="#unit-class">Unit</a>]</pre>

The units this player has selected; empty for other players (the game keeps only yours).

<a id="team-class"></a>

## Team class

A team: its players and its king.

| Type | Property | |
|---|---|---|
| <code>int</code> | <code><a href="#team-id"><b>id</b></a></code> | Its id. |
| <code>list[<a href="#player-class">Player</a>]</code> | <code><a href="#team-players"><b>players</b></a></code> <sub>read-only</sub> | The team's players. |
| <code><a href="#unit-class">Unit</a> &#124; None</code> | <code><a href="#team-king"><b>king</b></a></code> <sub>read-only</sub> | The team's king as a [Unit](API-World#unit-class), or None. |

| Returns | Method | |
|---|---|---|
| <code>float</code> | <code><a href="#team-leaked"><b>leaked</b></a>(wave: int &#124; None = None)</code> | Sum of the players' leaked percent for a wave (the current one by default). |

### Property documentation

<a id="team-id"></a>

#### id

<pre><b>id</b>: int</pre>

Its id.

<a id="team-players"></a>

#### players

<pre><b>players</b>: list[<a href="#player-class">Player</a>] [read-only]</pre>

The team's players.

<a id="team-king"></a>

#### king

<pre><b>king</b>: <a href="#unit-class">Unit</a> | None [read-only]</pre>

The team's king as a [Unit](API-World#unit-class), or None.

### Method documentation

<a id="team-leaked"></a>

#### leaked

<pre><b>leaked</b>(wave: int | None = None) -&gt; float</pre>

Sum of the players' leaked percent for a wave (the current one by default).

---

[Previous: User interface](API-User-interface) | [Next: Events](Events)
