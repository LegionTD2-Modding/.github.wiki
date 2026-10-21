# Game state

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;game</code> |

Read-only view of the game: players and units. Main thread only.

## Classes

| Class | |
|---|---|
| <code><a href="#unitdict-class"><b>UnitDict</b></a></code> | A unit as [unit](API-Game-state#unit) and [units](API-Game-state#units) give it. |

## Functions

| Returns | Function | |
|---|---|---|
| <code>int</code> | <code><a href="#local_player"><b>local_player</b></a>()</code> | The player slot you control (1 to 8). |
| <code><a href="#unitdict-class">UnitDict</a> &#124; None</code> | <code><a href="#unit"><b>unit</b></a>(unit_id: int)</code> | The unit with this id, or None. |
| <code>list[<a href="#unitdict-class">UnitDict</a>]</code> | <code><a href="#units"><b>units</b></a>()</code> | Every unit on the map. |
| <code>str</code> | <code><a href="#version"><b>version</b></a>()</code> | The running game's version (`gameversion.txt`), such as `26.10a`. |
| <code>str</code> | <code><a href="#built_for"><b>built_for</b></a>()</code> | The game version this ProLeak was built for. |
| <code>Literal[True] &#124; str</code> | <code><a href="#available"><b>available</b></a>(name: str)</code> | True when an event, an action (`actions.hire`) or a ProLeak feature (`world`) runs on this game. |

## Function documentation

<a id="local_player"></a>

### local_player

<pre><b>local_player</b>() -&gt; int</pre>

The player slot you control (1 to 8).

<a id="unit"></a>

### unit

<pre><b>unit</b>(unit_id: int) -&gt; <a href="#unitdict-class">UnitDict</a> | None</pre>

The unit with this id, or None.

In a wave a placed fighter sends a separate unit to fight: `wave_fighter` is that unit for a
placed fighter and `placed` is the placed fighter for a wave fighter; both are -1 otherwise.

<a id="units"></a>

### units

<pre><b>units</b>() -&gt; list[<a href="#unitdict-class">UnitDict</a>]</pre>

Every unit on the map.

<a id="version"></a>

### version

<pre><b>version</b>() -&gt; str</pre>

The running game's version (`gameversion.txt`), such as `26.10a`.

<a id="built_for"></a>

### built_for

<pre><b>built_for</b>() -&gt; str</pre>

The game version this ProLeak was built for.

<a id="available"></a>

### available

<pre><b>available</b>(name: str) -&gt; Literal[True] | str</pre>

True when an event, an action (`actions.hire`) or a ProLeak feature (`world`) runs on this game.

Otherwise the reason, as a string: what it depends on changed in the game, or is missing.
The player can run a changed one anyway from <code>Mods&nbsp;&gt;&nbsp;Advanced&nbsp;&gt;&nbsp;Game&nbsp;version</code>.

<a id="unitdict-class"></a>

## UnitDict class

A unit as [unit](API-Game-state#unit) and [units](API-Game-state#units) give it.

A plain `dict` with these keys.

| Type | Key | |
|---|---|---|
| <code>int</code> | <code><a href="#unitdict-id"><b>id</b></a></code> | Its id. |
| <code>str</code> | <code><a href="#unitdict-type"><b>type</b></a></code> | Its unit type id, such as `peewee_unit_id`. |
| <code>int</code> | <code><a href="#unitdict-owner"><b>owner</b></a></code> | Its owner's slot. |
| <code>float</code> | <code><a href="#unitdict-x"><b>x</b></a></code> | Map x position. |
| <code>float</code> | <code><a href="#unitdict-z"><b>z</b></a></code> | Map z position. |
| <code>bool</code> | <code><a href="#unitdict-alive"><b>alive</b></a></code> | True while it is alive. |
| <code>int</code> | <code><a href="#unitdict-placed"><b>placed</b></a></code> | For a wave fighter, the id of the placed fighter it fights for; else -1. |
| <code>int</code> | <code><a href="#unitdict-wave_fighter"><b>wave_fighter</b></a></code> | For a placed fighter, the id of the unit that fights for it during a wave; else -1. |

### Key documentation

<a id="unitdict-id"></a>

#### id

<pre><b>id</b>: int</pre>

Its id.

<a id="unitdict-type"></a>

#### type

<pre><b>type</b>: str</pre>

Its unit type id, such as `peewee_unit_id`.

<a id="unitdict-owner"></a>

#### owner

<pre><b>owner</b>: int</pre>

Its owner's slot.

<a id="unitdict-x"></a>

#### x

<pre><b>x</b>: float</pre>

Map x position.

<a id="unitdict-z"></a>

#### z

<pre><b>z</b>: float</pre>

Map z position.

<a id="unitdict-alive"></a>

#### alive

<pre><b>alive</b>: bool</pre>

True while it is alive.

<a id="unitdict-placed"></a>

#### placed

<pre><b>placed</b>: int</pre>

For a wave fighter, the id of the placed fighter it fights for; else -1.

<a id="unitdict-wave_fighter"></a>

#### wave_fighter

<pre><b>wave_fighter</b>: int</pre>

For a placed fighter, the id of the unit that fights for it during a wave; else -1.

---

[Previous: Game modes](API-Game-modes) | [Next: Logging](API-Logging)
