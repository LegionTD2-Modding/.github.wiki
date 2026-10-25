# Server kinds

```python
from proleak import server
```

What kind of server the game is connected to, and what that allows.

`server.kind` is one of `menu`, `official_ranked`, `official_casual`, `local`,
`unknown`. Capabilities: `observe` (always); `actions`, `cosmetics.modify` and
`raw.access` (local only).

[Functions](#functions) | [Values](#values)

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#allows"><b>allows</b></a>(capability: str)</code> | <code>bool</code> | True when `capability` is allowed on the current server. |
| <code><a href="#require"><b>require</b></a>(capability: str)</code> | <code>None</code> | Raise `NotAllowedHere` unless `capability` is allowed on the current server. |

<a id="allows"></a>

<div class="api-signature" markdown="1">

```python
# True when capability is allowed on the current server.
def allows(capability: str) -> bool
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>capability</code> | <code>str</code> | required | `observe`, `actions`, `cosmetics.modify` or `raw.access`. |

```python
from proleak import chat, server

@chat.command("gg")
def good_game(cmd):
    if server.allows("actions"):
        chat.send("gg wp")
    else:
        cmd.reply("sending needs a local game")
```

</details>

---

<a id="require"></a>

<div class="api-signature" markdown="1">

```python
# Raise NotAllowedHere unless capability is allowed on the current server.
def require(capability: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>capability</code> | <code>str</code> | required | `observe`, `actions`, `cosmetics.modify` or `raw.access`. |

```python
from proleak import camera, server

def tour():
    server.require("actions")           # NotAllowedHere off a local server
    camera.set(x=40, z=60, pitch=45)
```

</details>

## Values

| Value | Type | Description |
|---|---|---|
| <a id="kind"></a><code><b>kind</b></code> <sub>read-only</sub> | <code>str</code> | The kind of server the game is connected to: one of the values below. |
| <a id="menu"></a><code><b>MENU</b></code> <sub>read-only</sub> | <code>str</code> | In the menus, connected to no game. |
| <a id="official_ranked"></a><code><b>OFFICIAL_RANKED</b></code> <sub>read-only</sub> | <code>str</code> | A ranked game on the official servers. |
| <a id="official_casual"></a><code><b>OFFICIAL_CASUAL</b></code> <sub>read-only</sub> | <code>str</code> | Any other game on the official servers. |
| <a id="local"></a><code><b>LOCAL</b></code> <sub>read-only</sub> | <code>str</code> | A game on ProLeak's local server. |
| <a id="unknown"></a><code><b>UNKNOWN</b></code> <sub>read-only</sub> | <code>str</code> | A game ProLeak cannot place. |

---

[Previous: Raw game access](API-Raw-game-access) | [Next: Sounds](API-Sounds)
