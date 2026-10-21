# Player actions

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;actions</code> |

Act as the player. Needs the `actions` capability (local servers).

## Functions

| Returns | Function | |
|---|---|---|
| <code>bool</code> | <code><a href="#build"><b>build</b></a>(builder_unit: int, unit_type: str, x: float, z: float)</code> | Place `unit_type` at map point <code>(x,&nbsp;z)</code> with your builder unit. |
| <code>bool</code> | <code><a href="#train"><b>train</b></a>(unit: int, unit_type: str)</code> | Upgrade or train `unit` into `unit_type`. |
| <code>bool</code> | <code><a href="#hire"><b>hire</b></a>(unit: int, unit_type: str)</code> | Hire mercenary `unit_type` from `unit` (your king or barracks). |
| <code>bool</code> | <code><a href="#upgrade"><b>upgrade</b></a>(upgrade_id: str, level: int)</code> | Buy a king upgrade or Upgrade Supply, to `level` (the game's data calls these researches). |

## Detailed description

Each action returns True when the game's client accepts the order and sends it to the server,
and False when one of the client's own checks refuses it (not enough gold, a blocked square).

## Function documentation

<a id="build"></a>

### build

<pre><b>build</b>(builder_unit: int, unit_type: str, x: float, z: float) -&gt; bool</pre>

Place `unit_type` at map point <code>(x,&nbsp;z)</code> with your builder unit.

<a id="train"></a>

### train

<pre><b>train</b>(unit: int, unit_type: str) -&gt; bool</pre>

Upgrade or train `unit` into `unit_type`.

<a id="hire"></a>

### hire

<pre><b>hire</b>(unit: int, unit_type: str) -&gt; bool</pre>

Hire mercenary `unit_type` from `unit` (your king or barracks).

<a id="upgrade"></a>

### upgrade

<pre><b>upgrade</b>(upgrade_id: str, level: int) -&gt; bool</pre>

Buy a king upgrade or Upgrade Supply, to `level` (the game's data calls these researches).

---

[Previous: Mouse and keyboard](API-Mouse-and-keyboard) | [Next: Plugin lifecycle](API-Plugin-lifecycle)
