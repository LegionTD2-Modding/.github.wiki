# Player actions

```python
from proleak import actions
```

Act as the player. Needs the `actions` capability (local servers).

Each action returns True when the game's client accepts the order and sends it to the server,
and False when one of the client's own checks refuses it (not enough gold, a blocked square).

[Functions](#functions)

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#build"><b>build</b></a>(builder_unit: int, unit_type: str, x: float, z: float)</code> | <code>bool</code> | Place `unit_type` at map point <code>(x,&nbsp;z)</code> with your builder unit. |
| <code><a href="#train"><b>train</b></a>(unit: int, unit_type: str)</code> | <code>bool</code> | Train `unit_type` (a worker) at `unit`, as the player does from that unit's panel. |
| <code><a href="#hire"><b>hire</b></a>(unit: int, unit_type: str)</code> | <code>bool</code> | Hire mercenary `unit_type` from `unit` (your king or barracks). |
| <code><a href="#upgrade"><b>upgrade</b></a>(upgrade_id: str, level: int)</code> | <code>bool</code> | Buy a king upgrade or Upgrade Supply, to `level` (the game's data calls these researches). |

<a id="build"></a>

<div class="api-signature" markdown="1">

```python
# Place unit_type at map point (x, z) with your builder unit.
def build(builder_unit: int, unit_type: str, x: float, z: float) -> bool
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>builder_unit</code> | <code>int</code> | required | Your builder's unit id. |
| <code>unit_type</code> | <code>str</code> | required | The fighter's unit type id, such as `peewee_unit_id`. |
| <code>x</code> | <code>float</code> | required | The map point's x, on your grid. |
| <code>z</code> | <code>float</code> | required | The map point's z, on your grid. |

</details>

---

<a id="train"></a>

<div class="api-signature" markdown="1">

```python
# Train unit_type (a worker) at unit, as the player does from that unit's
# panel.
def train(unit: int, unit_type: str) -> bool
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit</code> | <code>int</code> | required | The id of your unit that trains workers, as its panel offers them. |
| <code>unit_type</code> | <code>str</code> | required | The worker's unit type id, such as `worker_unit_id`. |

</details>

---

<a id="hire"></a>

<div class="api-signature" markdown="1">

```python
# Hire mercenary unit_type from unit (your king or barracks).
def hire(unit: int, unit_type: str) -> bool
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit</code> | <code>int</code> | required | The id of your king or barracks. |
| <code>unit_type</code> | <code>str</code> | required | The mercenary's unit type id, such as `snail_unit_id`. |

</details>

---

<a id="upgrade"></a>

<div class="api-signature" markdown="1">

```python
# Buy a king upgrade or Upgrade Supply, to level (the game's data calls
# these researches).
def upgrade(upgrade_id: str, level: int) -> bool
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>upgrade_id</code> | <code>str</code> | required | The upgrade's id, such as `king_attack_research_id` or `upgrade_supply_research_id`. |
| <code>level</code> | <code>int</code> | required | The level the upgrade reaches. |

</details>

---

[Previous: Mouse and keyboard](API-Mouse-and-keyboard) | [Next: Plugin lifecycle](API-Plugin-lifecycle)
