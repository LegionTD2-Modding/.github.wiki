# Server kinds

```python
from proleak import server
```

What kind of server the game is connected to, and what that allows.

## Functions

| Returns | Function | Description |
|---|---|---|
| <code>bool</code> | <code><a href="#allows"><b>allows</b></a>(capability: str)</code> | True when `capability` is allowed on the current server. |
| <code>None</code> | <code><a href="#require"><b>require</b></a>(capability: str)</code> | Raise `NotAllowedHere` unless `capability` is allowed on the current server. |

## Values

| Type | Value | Description |
|---|---|---|
| <code>str</code> | <code><a href="#kind"><b>kind</b></a></code> <sub>read-only</sub> | The kind of server the game is connected to: one of the values below. |
| <code>str</code> | <code><a href="#menu"><b>MENU</b></a></code> <sub>read-only</sub> | In the menus, connected to no game. |
| <code>str</code> | <code><a href="#official_ranked"><b>OFFICIAL_RANKED</b></a></code> <sub>read-only</sub> | A ranked game on the official servers. |
| <code>str</code> | <code><a href="#official_casual"><b>OFFICIAL_CASUAL</b></a></code> <sub>read-only</sub> | Any other game on the official servers. |
| <code>str</code> | <code><a href="#local"><b>LOCAL</b></a></code> <sub>read-only</sub> | A game on ProLeak's local server. |
| <code>str</code> | <code><a href="#unknown"><b>UNKNOWN</b></a></code> <sub>read-only</sub> | A game ProLeak cannot place. |

## Detailed description

`server.kind` is one of `menu`, `official_ranked`, `official_casual`, `local`,
`unknown`. Capabilities: `observe` (always); `actions`, `cosmetics.modify` and
`raw.access` (local only).

## Function documentation

<a id="allows"></a>

### `allows`

<details class="api-signature" markdown="1">
<summary><code><b>allows</b>(capability) -&gt; bool</code></summary>

```python
def allows(capability: str) -> bool
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>capability</code> | <code>str</code> | required | `observe`, `actions`, `cosmetics.modify` or `raw.access`. |

</details>

True when `capability` is allowed on the current server.

<a id="require"></a>

### `require`

<details class="api-signature" markdown="1">
<summary><code><b>require</b>(capability) -&gt; None</code></summary>

```python
def require(capability: str) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>capability</code> | <code>str</code> | required | `observe`, `actions`, `cosmetics.modify` or `raw.access`. |

</details>

Raise `NotAllowedHere` unless `capability` is allowed on the current server.

## Value documentation

<a id="kind"></a>

### `kind`

<div class="api-signature" markdown="1">

```python
kind: str  # read-only
```

</div>

The kind of server the game is connected to: one of the values below.

<a id="menu"></a>

### `MENU`

<div class="api-signature" markdown="1">

```python
MENU: str  # read-only
```

</div>

In the menus, connected to no game.

<a id="official_ranked"></a>

### `OFFICIAL_RANKED`

<div class="api-signature" markdown="1">

```python
OFFICIAL_RANKED: str  # read-only
```

</div>

A ranked game on the official servers.

<a id="official_casual"></a>

### `OFFICIAL_CASUAL`

<div class="api-signature" markdown="1">

```python
OFFICIAL_CASUAL: str  # read-only
```

</div>

Any other game on the official servers.

<a id="local"></a>

### `LOCAL`

<div class="api-signature" markdown="1">

```python
LOCAL: str  # read-only
```

</div>

A game on ProLeak's local server.

<a id="unknown"></a>

### `UNKNOWN`

<div class="api-signature" markdown="1">

```python
UNKNOWN: str  # read-only
```

</div>

A game ProLeak cannot place.

---

[Previous: Raw game access](API-Raw-game-access) | [Next: Sounds](API-Sounds)
