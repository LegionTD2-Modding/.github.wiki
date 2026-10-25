# Sounds

```python
from proleak import sfx
```

Play sounds on this client only.

UI sounds have names (see [names](API-Sounds#names)): `"goodjob"`, `"round-start"`,
`"reached-king"`, `"click"`. Other game sounds are paths in the game's sound bank, such as
`"Sounds/Music/Menu"`.

[Functions](#functions)

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#names"><b>names</b></a>()</code> | <code>list[str]</code> | The UI sound names of the player's sound set, sorted; empty until the game has loaded them. |
| <code><a href="#play_ui"><b>play_ui</b></a>(name: str)</code> | <code>None</code> | A UI sound by its name. |
| <code><a href="#announce"><b>announce</b></a>(name: str)</code> | <code>None</code> | A UI sound by its name, on the announcer's channel. |
| <code><a href="#play_global"><b>play_global</b></a>(path: str)</code> | <code>None</code> | A sound file path from the game's sound bank, heard everywhere. |
| <code><a href="#play_at"><b>play_at</b></a>(path: str, x: float, z: float)</code> | <code>None</code> | A sound at map point <code>(x,&nbsp;z)</code>. |
| <code><a href="#play_from"><b>play_from</b></a>(path: str, unit: <a href="API-World#unit-class">Unit</a> &#124; int)</code> | <code>None</code> | A sound coming from `unit`, following it. |
| <code><a href="#what"><b>what</b></a>(unit: <a href="API-World#unit-class">Unit</a> &#124; int)</code> | <code>None</code> | The line `unit` says when the player selects it. |

<a id="names"></a>

<div class="api-signature" markdown="1">

```python
# The UI sound names of the player's sound set, sorted; empty until the game
# has loaded them.
def names() -> list[str]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import chat, sfx

@chat.command("sounds")
def sounds(cmd):
    cmd.reply(", ".join(sfx.names()))
```

</details>

---

<a id="play_ui"></a>

<div class="api-signature" markdown="1">

```python
# A UI sound by its name.
def play_ui(name: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The UI sound's name, one of [names](API-Sounds#names), such as `"goodjob"`. |

```python
from proleak import on, sfx

@on("wave.ended")
def done(ev):
    sfx.play_ui("goodjob")
```

</details>

---

<a id="announce"></a>

<div class="api-signature" markdown="1">

```python
# A UI sound by its name, on the announcer's channel.
def announce(name: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The UI sound's name, one of [names](API-Sounds#names), such as `"goodjob"`. |

```python
from proleak import on, sfx

@on("phase.changed")
def fight(ev):
    if ev.phase == "fight":
        sfx.announce("round-start")
```

</details>

---

<a id="play_global"></a>

<div class="api-signature" markdown="1">

```python
# A sound file path from the game's sound bank, heard everywhere.
def play_global(path: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | A path in the game's sound bank, such as `"Sounds/Effects/GoldCoins"`. |

```python
from proleak import on, sfx

@on("mercenary.sent")
def coins(ev):
    if ev.player.is_local:
        sfx.play_global("Sounds/Effects/GoldCoins")
```

</details>

---

<a id="play_at"></a>

<div class="api-signature" markdown="1">

```python
# A sound at map point (x, z).
def play_at(path: str, x: float, z: float) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | A path in the game's sound bank, such as `"Sounds/Effects/GoldCoins"`. |
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |

```python
from proleak import on, sfx

@on("ping.received")
def ping(ev):
    sfx.play_at("Sounds/Effects/GoldCoins", ev.x, ev.z)
```

</details>

---

<a id="play_from"></a>

<div class="api-signature" markdown="1">

```python
# A sound coming from unit, following it.
def play_from(path: str, unit: Unit | int) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | A path in the game's sound bank, such as `"Sounds/Effects/GoldCoins"`. |
| <code>unit</code> | <code><a href="API-World#unit-class">Unit</a> &#124; int</code> | required | The unit, as a [Unit](API-World#unit-class) or its id. |

```python
from proleak import on, sfx

@on("unit.upgraded")
def upgraded(ev):
    if ev.player.is_local:
        sfx.play_from("Sounds/Effects/GoldCoins", ev.unit)
```

</details>

---

<a id="what"></a>

<div class="api-signature" markdown="1">

```python
# The line unit says when the player selects it.
def what(unit: Unit | int) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit</code> | <code><a href="API-World#unit-class">Unit</a> &#124; int</code> | required | The unit, as a [Unit](API-World#unit-class) or its id. |

```python
from proleak import input, sfx

@input.hover
def greet(ev):
    if ev.unit is not None:
        sfx.what(ev.unit)
```

</details>

---

[Previous: Server kinds](API-Server-kinds) | [Next: Timers](API-Timers)
