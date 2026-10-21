# Server kinds

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;server</code> |

What kind of server the game is connected to, and what that allows.

## Functions

| Returns | Function | |
|---|---|---|
| <code>bool</code> | <code><a href="#allows"><b>allows</b></a>(capability: str)</code> | True when `capability` is allowed on the current server. |
| <code>None</code> | <code><a href="#require"><b>require</b></a>(capability: str)</code> | Raise `NotAllowedHere` unless `capability` is allowed on the current server. |

## Values

| Type | Value | |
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

### allows

<pre><b>allows</b>(capability: str) -&gt; bool</pre>

True when `capability` is allowed on the current server.

<a id="require"></a>

### require

<pre><b>require</b>(capability: str) -&gt; None</pre>

Raise `NotAllowedHere` unless `capability` is allowed on the current server.

## Value documentation

<a id="kind"></a>

### kind

<pre><b>kind</b>: str [read-only]</pre>

The kind of server the game is connected to: one of the values below.

<a id="menu"></a>

### MENU

<pre><b>MENU</b>: str [read-only]</pre>

In the menus, connected to no game.

<a id="official_ranked"></a>

### OFFICIAL_RANKED

<pre><b>OFFICIAL_RANKED</b>: str [read-only]</pre>

A ranked game on the official servers.

<a id="official_casual"></a>

### OFFICIAL_CASUAL

<pre><b>OFFICIAL_CASUAL</b>: str [read-only]</pre>

Any other game on the official servers.

<a id="local"></a>

### LOCAL

<pre><b>LOCAL</b>: str [read-only]</pre>

A game on ProLeak's local server.

<a id="unknown"></a>

### UNKNOWN

<pre><b>UNKNOWN</b>: str [read-only]</pre>

A game ProLeak cannot place.

---

[Previous: Raw game access](API-Raw-game-access) | [Next: Sounds](API-Sounds)
