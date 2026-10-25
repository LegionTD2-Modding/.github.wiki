# Sounds

```python
from proleak import sfx
```

Play sounds on this client only.

## Functions

| Returns | Function | Description |
|---|---|---|
| <code>list[str]</code> | <code><a href="#names"><b>names</b></a>()</code> | The UI sound names of the player's sound set, sorted; empty until the game has loaded them. |
| <code>None</code> | <code><a href="#play_ui"><b>play_ui</b></a>(name: str)</code> | A UI sound by its name. |
| <code>None</code> | <code><a href="#announce"><b>announce</b></a>(name: str)</code> | A UI sound by its name, on the announcer's channel. |
| <code>None</code> | <code><a href="#play_global"><b>play_global</b></a>(path: str)</code> | A sound file path from the game's sound bank, heard everywhere. |
| <code>None</code> | <code><a href="#play_at"><b>play_at</b></a>(path: str, x: float, z: float)</code> | A sound at map point <code>(x,&nbsp;z)</code>. |
| <code>None</code> | <code><a href="#play_from"><b>play_from</b></a>(path: str, unit: <a href="API-World#unit-class">Unit</a> &#124; int)</code> | A sound coming from `unit`, following it. |
| <code>None</code> | <code><a href="#what"><b>what</b></a>(unit: <a href="API-World#unit-class">Unit</a> &#124; int)</code> | The line `unit` says when the player selects it. |

## Detailed description

UI sounds have names (see [names](API-Sounds#names)): `"goodjob"`, `"round-start"`,
`"reached-king"`, `"click"`. Other game sounds are paths in the game's sound bank, such as
`"Sounds/Music/Menu"`.

## Function documentation

<a id="names"></a>

### `names`

<div class="api-signature" markdown="1">

```python
def names() -> list[str]
```

</div>

The UI sound names of the player's sound set, sorted; empty until the game has loaded them.

<a id="play_ui"></a>

### `play_ui`

<details class="api-signature" markdown="1">
<summary><code><b>play_ui</b>(name) -&gt; None</code></summary>

```python
def play_ui(name: str) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The UI sound's name, one of [names](API-Sounds#names), such as `"goodjob"`. |

</details>

A UI sound by its name.

<a id="announce"></a>

### `announce`

<details class="api-signature" markdown="1">
<summary><code><b>announce</b>(name) -&gt; None</code></summary>

```python
def announce(name: str) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The UI sound's name, one of [names](API-Sounds#names), such as `"goodjob"`. |

</details>

A UI sound by its name, on the announcer's channel.

<a id="play_global"></a>

### `play_global`

<details class="api-signature" markdown="1">
<summary><code><b>play_global</b>(path) -&gt; None</code></summary>

```python
def play_global(path: str) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | A path in the game's sound bank, such as `"Sounds/Effects/GoldCoins"`. |

</details>

A sound file path from the game's sound bank, heard everywhere.

<a id="play_at"></a>

### `play_at`

<details class="api-signature" markdown="1">
<summary><code><b>play_at</b>(path, x, z) -&gt; None</code></summary>

```python
def play_at(path: str, x: float, z: float) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | A path in the game's sound bank, such as `"Sounds/Effects/GoldCoins"`. |
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |

</details>

A sound at map point <code>(x,&nbsp;z)</code>.

<a id="play_from"></a>

### `play_from`

<details class="api-signature" markdown="1">
<summary><code><b>play_from</b>(path, unit) -&gt; None</code></summary>

```python
def play_from(path: str, unit: Unit | int) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | A path in the game's sound bank, such as `"Sounds/Effects/GoldCoins"`. |
| <code>unit</code> | <code><a href="API-World#unit-class">Unit</a> &#124; int</code> | required | The unit, as a [Unit](API-World#unit-class) or its id. |

</details>

A sound coming from `unit`, following it.

<a id="what"></a>

### `what`

<details class="api-signature" markdown="1">
<summary><code><b>what</b>(unit) -&gt; None</code></summary>

```python
def what(unit: Unit | int) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit</code> | <code><a href="API-World#unit-class">Unit</a> &#124; int</code> | required | The unit, as a [Unit](API-World#unit-class) or its id. |

</details>

The line `unit` says when the player selects it.

---

[Previous: Server kinds](API-Server-kinds) | [Next: Timers](API-Timers)
