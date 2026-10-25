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

| Returns | Function | Description |
|---|---|---|
| <code>int</code> | <code><a href="#local_player"><b>local_player</b></a>()</code> | The player slot you control (1 to 8). |
| <code><a href="#unitdict-class">UnitDict</a> &#124; None</code> | <code><a href="#unit"><b>unit</b></a>(unit_id: int)</code> | The unit with this id, or None. |
| <code>list[<a href="#unitdict-class">UnitDict</a>]</code> | <code><a href="#units"><b>units</b></a>()</code> | Every unit on the map. |
| <code>str</code> | <code><a href="#version"><b>version</b></a>()</code> | The running game's version (`gameversion.txt`), such as `26.10a`. |
| <code>str</code> | <code><a href="#built_for"><b>built_for</b></a>()</code> | The game version this ProLeak was built for. |
| <code>Literal[True] &#124; str</code> | <code><a href="#available"><b>available</b></a>(name: str)</code> | True when an event, an action (`actions.hire`) or a ProLeak feature (`world`) runs on this game. |

## Function documentation

<a id="local_player"></a>

### `local_player`

<div class="api-signature" markdown="1">

```python
def local_player() -> int
```

</div>

The player slot you control (1 to 8).

<a id="unit"></a>

### `unit`

<details class="api-signature" markdown="1">
<summary><code><b>unit</b>(unit_id) -&gt; UnitDict | None</code></summary>

```python
def unit(unit_id: int) -> UnitDict | None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit_id</code> | <code>int</code> | required | The unit's id, as events and [units](API-Game-state#units) give it. |

</details>

The unit with this id, or None.

In a wave a placed fighter sends a separate unit to fight: `wave_fighter` is that unit for a
placed fighter and `placed` is the placed fighter for a wave fighter; both are -1 otherwise.

<a id="units"></a>

### `units`

<div class="api-signature" markdown="1">

```python
def units() -> list[UnitDict]
```

</div>

Every unit on the map.

<a id="version"></a>

### `version`

<div class="api-signature" markdown="1">

```python
def version() -> str
```

</div>

The running game's version (`gameversion.txt`), such as `26.10a`.

<a id="built_for"></a>

### `built_for`

<div class="api-signature" markdown="1">

```python
def built_for() -> str
```

</div>

The game version this ProLeak was built for.

<a id="available"></a>

### `available`

<details class="api-signature" markdown="1">
<summary><code><b>available</b>(name) -&gt; Literal[True] | str</code></summary>

```python
def available(name: str) -> Literal[True] | str
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | An event's name (`wave_started`), an action's feature id (`actions.hire`) or a ProLeak feature (`world`, `ui`, `assets.models`). |

</details>

True when an event, an action (`actions.hire`) or a ProLeak feature (`world`) runs on this game.

Otherwise the reason, as a string: what it depends on changed in the game, or is missing.
The player can run a changed one anyway from <code>Mods&nbsp;&gt;&nbsp;Advanced&nbsp;&gt;&nbsp;Game&nbsp;version</code>.

<a id="unitdict-class"></a>

## UnitDict class

A unit as [unit](API-Game-state#unit) and [units](API-Game-state#units) give it.

A plain `dict` with these keys.

| Type | Key | Description |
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

#### `id`

<div class="api-signature" markdown="1">

```python
id: int
```

</div>

Its id.

<a id="unitdict-type"></a>

#### `type`

<div class="api-signature" markdown="1">

```python
type: str
```

</div>

Its unit type id, such as `peewee_unit_id`.

<a id="unitdict-owner"></a>

#### `owner`

<div class="api-signature" markdown="1">

```python
owner: int
```

</div>

Its owner's slot.

<a id="unitdict-x"></a>

#### `x`

<div class="api-signature" markdown="1">

```python
x: float
```

</div>

Map x position.

<a id="unitdict-z"></a>

#### `z`

<div class="api-signature" markdown="1">

```python
z: float
```

</div>

Map z position.

<a id="unitdict-alive"></a>

#### `alive`

<div class="api-signature" markdown="1">

```python
alive: bool
```

</div>

True while it is alive.

<a id="unitdict-placed"></a>

#### `placed`

<div class="api-signature" markdown="1">

```python
placed: int
```

</div>

For a wave fighter, the id of the placed fighter it fights for; else -1.

<a id="unitdict-wave_fighter"></a>

#### `wave_fighter`

<div class="api-signature" markdown="1">

```python
wave_fighter: int
```

</div>

For a placed fighter, the id of the unit that fights for it during a wave; else -1.

---

[Previous: Game modes](API-Game-modes) | [Next: Logging](API-Logging)
