# Game state

```python
from proleak import game
```

Read-only view of the game: players and units. Main thread only.

## Classes

| Class | Description |
|---|---|
| <code><a href="#unitdict-class"><b>UnitDict</b></a></code> | A unit as [unit](API-Game-state#unit) and [units](API-Game-state#units) give it. |

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#local_player"><b>local_player</b></a>()</code> | <code>int</code> | The player slot you control (1 to 8). |
| <code><a href="#unit"><b>unit</b></a>(unit_id: int)</code> | <code><a href="#unitdict-class">UnitDict</a> &#124; None</code> | The unit with this id, or None. |
| <code><a href="#units"><b>units</b></a>()</code> | <code>list[<a href="#unitdict-class">UnitDict</a>]</code> | Every unit on the map. |
| <code><a href="#version"><b>version</b></a>()</code> | <code>str</code> | The running game's version (`gameversion.txt`), such as `26.10a`. |
| <code><a href="#built_for"><b>built_for</b></a>()</code> | <code>str</code> | The game version this ProLeak was built for. |
| <code><a href="#available"><b>available</b></a>(name: str)</code> | <code>Literal[True] &#124; str</code> | True when an event, an action (`actions.hire`) or a ProLeak feature (`world`) runs on this game. |

## Function documentation

<a id="local_player"></a>

<div class="api-signature" markdown="1">

```python
# The player slot you control (1 to 8).
def local_player() -> int
```

</div>

<a id="unit"></a>

<div class="api-signature" markdown="1">

```python
# The unit with this id, or None.
def unit(unit_id: int) -> UnitDict | None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

In a wave a placed fighter sends a separate unit to fight: `wave_fighter` is that unit for a
placed fighter and `placed` is the placed fighter for a wave fighter; both are -1 otherwise.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit_id</code> | <code>int</code> | required | The unit's id, as events and [units](API-Game-state#units) give it. |

</details>

<a id="units"></a>

<div class="api-signature" markdown="1">

```python
# Every unit on the map.
def units() -> list[UnitDict]
```

</div>

<a id="version"></a>

<div class="api-signature" markdown="1">

```python
# The running game's version (gameversion.txt), such as 26.10a.
def version() -> str
```

</div>

<a id="built_for"></a>

<div class="api-signature" markdown="1">

```python
# The game version this ProLeak was built for.
def built_for() -> str
```

</div>

<a id="available"></a>

<div class="api-signature" markdown="1">

```python
# True when an event, an action (actions.hire) or a ProLeak feature (world)
# runs on this game.
def available(name: str) -> Literal[True] | str
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

Otherwise the reason, as a string: what it depends on changed in the game, or is missing.
The player can run a changed one anyway from <code>Mods&nbsp;&gt;&nbsp;Advanced&nbsp;&gt;&nbsp;Game&nbsp;version</code>.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | An event's name (`wave_started`), an action's feature id (`actions.hire`) or a ProLeak feature (`world`, `ui`, `assets.models`). |

</details>

<a id="unitdict-class"></a>

<div class="api-signature" markdown="1">

```python
# A unit as unit and units give it.
class UnitDict(TypedDict)
```

</div>

A plain `dict` with these keys.

| Key | Type | Description |
|---|---|---|
| <code><a href="#unitdict-id"><b>id</b></a></code> | <code>int</code> | Its id. |
| <code><a href="#unitdict-type"><b>type</b></a></code> | <code>str</code> | Its unit type id, such as `peewee_unit_id`. |
| <code><a href="#unitdict-owner"><b>owner</b></a></code> | <code>int</code> | Its owner's slot. |
| <code><a href="#unitdict-x"><b>x</b></a></code> | <code>float</code> | Map x position. |
| <code><a href="#unitdict-z"><b>z</b></a></code> | <code>float</code> | Map z position. |
| <code><a href="#unitdict-alive"><b>alive</b></a></code> | <code>bool</code> | True while it is alive. |
| <code><a href="#unitdict-placed"><b>placed</b></a></code> | <code>int</code> | For a wave fighter, the id of the placed fighter it fights for; else -1. |
| <code><a href="#unitdict-wave_fighter"><b>wave_fighter</b></a></code> | <code>int</code> | For a placed fighter, the id of the unit that fights for it during a wave; else -1. |

### Key documentation

<a id="unitdict-id"></a>

<div class="api-signature" markdown="1">

```python
# Its id.
id: int
```

</div>

<a id="unitdict-type"></a>

<div class="api-signature" markdown="1">

```python
# Its unit type id, such as peewee_unit_id.
type: str
```

</div>

<a id="unitdict-owner"></a>

<div class="api-signature" markdown="1">

```python
# Its owner's slot.
owner: int
```

</div>

<a id="unitdict-x"></a>

<div class="api-signature" markdown="1">

```python
# Map x position.
x: float
```

</div>

<a id="unitdict-z"></a>

<div class="api-signature" markdown="1">

```python
# Map z position.
z: float
```

</div>

<a id="unitdict-alive"></a>

<div class="api-signature" markdown="1">

```python
# True while it is alive.
alive: bool
```

</div>

<a id="unitdict-placed"></a>

<div class="api-signature" markdown="1">

```python
# For a wave fighter, the id of the placed fighter it fights for; else -1.
placed: int
```

</div>

<a id="unitdict-wave_fighter"></a>

<div class="api-signature" markdown="1">

```python
# For a placed fighter, the id of the unit that fights for it during a wave;
# else -1.
wave_fighter: int
```

</div>

---

[Previous: Game modes](API-Game-modes) | [Next: Logging](API-Logging)
