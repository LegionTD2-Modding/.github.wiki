# Game state

```python
from proleak import game
```

Read-only view of the game: players and units. Main thread only.

[Classes](#classes) | [Functions](#functions)

## Classes

| Class | Description |
|---|---|
| <code><a href="#unitdict-class"><b>UnitDict</b></a></code> | A unit as [unit](API-Game-state#unit) and [units](API-Game-state#units) give it. |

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
| <a id="unitdict-id"></a><code><b>id</b></code> | <code>int</code> | Its id. |
| <a id="unitdict-type"></a><code><b>type</b></code> | <code>str</code> | Its unit type id, such as `peewee_unit_id`. |
| <a id="unitdict-owner"></a><code><b>owner</b></code> | <code>int</code> | Its owner's slot. |
| <a id="unitdict-x"></a><code><b>x</b></code> | <code>float</code> | Map x position. |
| <a id="unitdict-z"></a><code><b>z</b></code> | <code>float</code> | Map z position. |
| <a id="unitdict-alive"></a><code><b>alive</b></code> | <code>bool</code> | True while it is alive. |
| <a id="unitdict-placed"></a><code><b>placed</b></code> | <code>int</code> | For a wave fighter, the id of the placed fighter it fights for; else -1. |
| <a id="unitdict-wave_fighter"></a><code><b>wave_fighter</b></code> | <code>int</code> | For a placed fighter, the id of the unit that fights for it during a wave; else -1. |

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#local_player"><b>local_player</b></a>()</code> | <code>int</code> | The player slot you control (1 to 8). |
| <code><a href="#unit"><b>unit</b></a>(unit_id: int)</code> | <code><a href="#unitdict-class">UnitDict</a> &#124; None</code> | The unit with this id, or None. |
| <code><a href="#units"><b>units</b></a>()</code> | <code>list[<a href="#unitdict-class">UnitDict</a>]</code> | Every unit on the map. |
| <code><a href="#version"><b>version</b></a>()</code> | <code>str</code> | The running game's version (`gameversion.txt`), such as `26.10a`. |
| <code><a href="#built_for"><b>built_for</b></a>()</code> | <code>str</code> | The game version this ProLeak was built for. |
| <code><a href="#available"><b>available</b></a>(name: str)</code> | <code>Literal[True] &#124; str</code> | True when an event, an action (`actions.hire`) or a ProLeak feature (`world`) runs on this game. |

<a id="local_player"></a>

<div class="api-signature" markdown="1">

```python
# The player slot you control (1 to 8).
def local_player() -> int
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import game, log, on

@on("unit.built")
def mine(ev):
    if ev.player == game.local_player():
        log.info(f"you placed {ev.info.name}")
```

</details>

---

<a id="unit"></a>

<div class="api-signature" markdown="1">

```python
# The unit with this id, or None.
def unit(unit_id: int) -> UnitDict | None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

In a wave a placed fighter sends a separate unit to fight: `wave_fighter` is that unit for a
placed fighter and `placed` is the placed fighter for a wave fighter; both are -1 otherwise.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit_id</code> | <code>int</code> | required | The unit's id, as events and [units](API-Game-state#units) give it. |

```python
from proleak import game, log

for u in game.units():
    if u["wave_fighter"] >= 0:
        fighter = game.unit(u["wave_fighter"])  # the unit fighting for it this wave
        if fighter is not None:
            log.info(f"{u['type']} fights at {fighter['x']:.0f}, {fighter['z']:.0f}")
```

</details>

---

<a id="units"></a>

<div class="api-signature" markdown="1">

```python
# Every unit on the map.
def units() -> list[UnitDict]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import game

mine = [u for u in game.units() if u["owner"] == game.local_player() and u["alive"]]
```

</details>

---

<a id="version"></a>

<div class="api-signature" markdown="1">

```python
# The running game's version (gameversion.txt), such as 26.10a.
def version() -> str
```

</div>

---

<a id="built_for"></a>

<div class="api-signature" markdown="1">

```python
# The game version this ProLeak was built for.
def built_for() -> str
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import game, log

if game.version() != game.built_for():
    log.warning(f"ProLeak was built for {game.built_for()}, the game is {game.version()}")
```

</details>

---

<a id="available"></a>

<div class="api-signature" markdown="1">

```python
# True when an event, an action (actions.hire) or a ProLeak feature (world)
# runs on this game.
def available(name: str) -> Literal[True] | str
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

Otherwise the reason, as a string: what it depends on changed in the game, or is missing.
The player can run a changed one anyway from <code>Mods&nbsp;&gt;&nbsp;Advanced&nbsp;&gt;&nbsp;Game&nbsp;version</code>.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | An event's name (`wave_started`), an action's feature id (`actions.hire`) or a ProLeak feature (`world`, `ui`, `assets.models`). |

```python
from proleak import chat, game

reason = game.available("actions.hire")
if reason is not True:
    chat.say(f"hiring is off: {reason}")
```

</details>

---

[Previous: Game modes](API-Game-modes) | [Next: Logging](API-Logging)
