# Server kinds

```python
from proleak import server
```

What kind of server the game is connected to, and what that allows.

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#allows"><b>allows</b></a>(capability: str)</code> | <code>bool</code> | True when `capability` is allowed on the current server. |
| <code><a href="#require"><b>require</b></a>(capability: str)</code> | <code>None</code> | Raise `NotAllowedHere` unless `capability` is allowed on the current server. |

## Values

| Value | Type | Description |
|---|---|---|
| <code><a href="#kind"><b>kind</b></a></code> <sub>read-only</sub> | <code>str</code> | The kind of server the game is connected to: one of the values below. |
| <code><a href="#menu"><b>MENU</b></a></code> <sub>read-only</sub> | <code>str</code> | In the menus, connected to no game. |
| <code><a href="#official_ranked"><b>OFFICIAL_RANKED</b></a></code> <sub>read-only</sub> | <code>str</code> | A ranked game on the official servers. |
| <code><a href="#official_casual"><b>OFFICIAL_CASUAL</b></a></code> <sub>read-only</sub> | <code>str</code> | Any other game on the official servers. |
| <code><a href="#local"><b>LOCAL</b></a></code> <sub>read-only</sub> | <code>str</code> | A game on ProLeak's local server. |
| <code><a href="#unknown"><b>UNKNOWN</b></a></code> <sub>read-only</sub> | <code>str</code> | A game ProLeak cannot place. |

## Detailed description

`server.kind` is one of `menu`, `official_ranked`, `official_casual`, `local`,
`unknown`. Capabilities: `observe` (always); `actions`, `cosmetics.modify` and
`raw.access` (local only).

## Function documentation

<a id="allows"></a>

<div class="api-signature" markdown="1">

```python
# True when capability is allowed on the current server.
def allows(capability: str) -> bool
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>capability</code> | <code>str</code> | required | `observe`, `actions`, `cosmetics.modify` or `raw.access`. |

</details>

<a id="require"></a>

<div class="api-signature" markdown="1">

```python
# Raise NotAllowedHere unless capability is allowed on the current server.
def require(capability: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>capability</code> | <code>str</code> | required | `observe`, `actions`, `cosmetics.modify` or `raw.access`. |

</details>

## Value documentation

<a id="kind"></a>

<div class="api-signature" markdown="1">

```python
# The kind of server the game is connected to: one of the values below.
kind: str  # read-only
```

</div>

<a id="menu"></a>

<div class="api-signature" markdown="1">

```python
# In the menus, connected to no game.
MENU: str  # read-only
```

</div>

<a id="official_ranked"></a>

<div class="api-signature" markdown="1">

```python
# A ranked game on the official servers.
OFFICIAL_RANKED: str  # read-only
```

</div>

<a id="official_casual"></a>

<div class="api-signature" markdown="1">

```python
# Any other game on the official servers.
OFFICIAL_CASUAL: str  # read-only
```

</div>

<a id="local"></a>

<div class="api-signature" markdown="1">

```python
# A game on ProLeak's local server.
LOCAL: str  # read-only
```

</div>

<a id="unknown"></a>

<div class="api-signature" markdown="1">

```python
# A game ProLeak cannot place.
UNKNOWN: str  # read-only
```

</div>

---

[Previous: Raw game access](API-Raw-game-access) | [Next: Sounds](API-Sounds)
