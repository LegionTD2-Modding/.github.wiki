# Mouse and keyboard

```python
from proleak import input
```

Mouse and keyboard hooks. Handlers observe; they cannot block the game's own input.

[Functions](#functions)

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#click"><b>click</b></a>(fn: <a href="API#handler">Handler</a> &#124; None = None, button: int = 0)</code> | <code>Callable</code> | Call `fn(ev)` on clicks of `button`. |
| <code><a href="#hover"><b>hover</b></a>(fn: <a href="API#handler">Handler</a>)</code> | <code><a href="API#handler">Handler</a></code> | Call `fn(ev)` when the cursor moves onto a unit (`ev.unit`). |
| <code><a href="#key"><b>key</b></a>(name: str, fn: <a href="API#handler">Handler</a> &#124; None = None, shift: bool = False, ctrl: bool = False, alt: bool = False)</code> | <code>Callable</code> | Call `fn(ev)` when key `name` is pressed with exactly these modifiers. |

<a id="click"></a>

<div class="api-signature" markdown="1">

```python
# Call fn(ev) on clicks of button. ev has screen and world positions and
# ev.unit, a Unit (None when no unit is under the cursor).
def click(fn: Handler | None = None, button: int = 0) -> Callable
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code><a href="API#handler">Handler</a> &#124; None</code> | <code>None</code> | Called with the click's event. None: `click` returns a decorator. |
| <code>button</code> | <code>int</code> | <code>0</code> | The mouse button: 0 left, 1 right. |

```python
from proleak import input, log

@input.click(button=1)
def right_click(ev):
    if ev.unit is not None:
        log.info(f"{ev.unit.name} at {ev.world_x:.0f}, {ev.world_z:.0f}")
```

</details>

---

<a id="hover"></a>

<div class="api-signature" markdown="1">

```python
# Call fn(ev) when the cursor moves onto a unit (ev.unit).
def hover(fn: Handler) -> Handler
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code><a href="API#handler">Handler</a></code> | required | Called with the event; `ev.unit` is the unit under the cursor. |

```python
from proleak import input, ui

@input.hover
def health(ev):
    if ev.unit is not None:
        ui.nameplate(ev.unit, f"{ev.unit.hp:.0f} hp")
```

</details>

---

<a id="key"></a>

<div class="api-signature" markdown="1">

```python
# Call fn(ev) when key name is pressed with exactly these modifiers.
def key(
    name: str,
    fn: Handler | None = None,
    shift: bool = False,
    ctrl: bool = False,
    alt: bool = False,
) -> Callable
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | A Unity KeyCode name, such as `"F"`, `"F5"` or `"Alpha1"`. |
| <code>fn</code> | <code><a href="API#handler">Handler</a> &#124; None</code> | <code>None</code> | Called with the key's event. None: `key` returns a decorator. |
| <code>shift</code> | <code>bool</code> | <code>False</code> | Whether Shift must be held. |
| <code>ctrl</code> | <code>bool</code> | <code>False</code> | Whether Ctrl must be held. |
| <code>alt</code> | <code>bool</code> | <code>False</code> | Whether Alt must be held. |

```python
from proleak import input, ui

@input.key("F5", shift=True)
def overview(ev):
    ui.open("overview")
```

</details>

---

[Previous: Logging](API-Logging) | [Next: Player actions](API-Player-actions)
