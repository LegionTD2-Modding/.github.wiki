# Player actions

```python
from proleak import actions
```

Act as the player. Needs the `actions` capability (local servers).

## Functions

| Returns | Function | Description |
|---|---|---|
| <code>bool</code> | <code><a href="#build"><b>build</b></a>(builder_unit: int, unit_type: str, x: float, z: float)</code> | Place `unit_type` at map point <code>(x,&nbsp;z)</code> with your builder unit. |
| <code>bool</code> | <code><a href="#train"><b>train</b></a>(unit: int, unit_type: str)</code> | Train `unit_type` (a worker) at `unit`, as the player does from that unit's panel. |
| <code>bool</code> | <code><a href="#hire"><b>hire</b></a>(unit: int, unit_type: str)</code> | Hire mercenary `unit_type` from `unit` (your king or barracks). |
| <code>bool</code> | <code><a href="#upgrade"><b>upgrade</b></a>(upgrade_id: str, level: int)</code> | Buy a king upgrade or Upgrade Supply, to `level` (the game's data calls these researches). |

## Detailed description

Each action returns True when the game's client accepts the order and sends it to the server,
and False when one of the client's own checks refuses it (not enough gold, a blocked square).

## Function documentation

<a id="build"></a>

### `build`

<details class="api-signature" markdown="1">
<summary><code><b>build</b>(builder_unit, unit_type, x, z) -&gt; bool</code></summary>

```python
def build(builder_unit: int, unit_type: str, x: float, z: float) -> bool
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>builder_unit</code> | <code>int</code> | required | Your builder's unit id. |
| <code>unit_type</code> | <code>str</code> | required | The fighter's unit type id, such as `peewee_unit_id`. |
| <code>x</code> | <code>float</code> | required | The map point's x, on your grid. |
| <code>z</code> | <code>float</code> | required | The map point's z, on your grid. |

</details>

Place `unit_type` at map point <code>(x,&nbsp;z)</code> with your builder unit.

<a id="train"></a>

### `train`

<details class="api-signature" markdown="1">
<summary><code><b>train</b>(unit, unit_type) -&gt; bool</code></summary>

```python
def train(unit: int, unit_type: str) -> bool
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit</code> | <code>int</code> | required | The id of your unit that trains workers, as its panel offers them. |
| <code>unit_type</code> | <code>str</code> | required | The worker's unit type id, such as `worker_unit_id`. |

</details>

Train `unit_type` (a worker) at `unit`, as the player does from that unit's panel.

<a id="hire"></a>

### `hire`

<details class="api-signature" markdown="1">
<summary><code><b>hire</b>(unit, unit_type) -&gt; bool</code></summary>

```python
def hire(unit: int, unit_type: str) -> bool
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit</code> | <code>int</code> | required | The id of your king or barracks. |
| <code>unit_type</code> | <code>str</code> | required | The mercenary's unit type id, such as `snail_unit_id`. |

</details>

Hire mercenary `unit_type` from `unit` (your king or barracks).

<a id="upgrade"></a>

### `upgrade`

<details class="api-signature" markdown="1">
<summary><code><b>upgrade</b>(upgrade_id, level) -&gt; bool</code></summary>

```python
def upgrade(upgrade_id: str, level: int) -> bool
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>upgrade_id</code> | <code>str</code> | required | The upgrade's id, such as `king_attack_research_id` or `upgrade_supply_research_id`. |
| <code>level</code> | <code>int</code> | required | The level the upgrade reaches. |

</details>

Buy a king upgrade or Upgrade Supply, to `level` (the game's data calls these researches).

---

[Previous: Mouse and keyboard](API-Mouse-and-keyboard) | [Next: Plugin lifecycle](API-Plugin-lifecycle)
