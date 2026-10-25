# Mouse and keyboard

```python
from proleak import input
```

Mouse and keyboard hooks. Handlers observe; they cannot block the game's own input.

## Functions

| Returns | Function | Description |
|---|---|---|
| <code>Callable</code> | <code><a href="#click"><b>click</b></a>(fn: <a href="API#handler">Handler</a> &#124; None = None, button: int = 0)</code> | Call `fn(ev)` on clicks of `button`. |
| <code><a href="API#handler">Handler</a></code> | <code><a href="#hover"><b>hover</b></a>(fn: <a href="API#handler">Handler</a>)</code> | Call `fn(ev)` when the cursor moves onto a unit (`ev.unit`). |
| <code>Callable</code> | <code><a href="#key"><b>key</b></a>(name: str, fn: <a href="API#handler">Handler</a> &#124; None = None, shift: bool = False, ctrl: bool = False, alt: bool = False)</code> | Call `fn(ev)` when key `name` is pressed with exactly these modifiers. |

## Function documentation

<a id="click"></a>

### `click`

<details class="api-signature" markdown="1">
<summary><code><b>click</b>(fn, button) -&gt; Callable</code></summary>

```python
def click(fn: Handler | None = None, button: int = 0) -> Callable
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code><a href="API#handler">Handler</a> &#124; None</code> | <code>None</code> | Called with the click's event. None: `click` returns a decorator. |
| <code>button</code> | <code>int</code> | <code>0</code> | The mouse button: 0 left, 1 right. |

</details>

Call `fn(ev)` on clicks of `button`. `ev` has screen and world positions and `ev.unit`, a
[Unit](API-World#unit-class) (None when no unit is under the cursor).

<a id="hover"></a>

### `hover`

<details class="api-signature" markdown="1">
<summary><code><b>hover</b>(fn) -&gt; Handler</code></summary>

```python
def hover(fn: Handler) -> Handler
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code><a href="API#handler">Handler</a></code> | required | Called with the event; `ev.unit` is the unit under the cursor. |

</details>

Call `fn(ev)` when the cursor moves onto a unit (`ev.unit`).

<a id="key"></a>

### `key`

<details class="api-signature" markdown="1">
<summary><code><b>key</b>(name, fn, shift, ctrl, alt) -&gt; Callable</code></summary>

```python
def key(
    name: str,
    fn: Handler | None = None,
    shift: bool = False,
    ctrl: bool = False,
    alt: bool = False,
) -> Callable
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | A Unity KeyCode name, such as `"F"`, `"F5"` or `"Alpha1"`. |
| <code>fn</code> | <code><a href="API#handler">Handler</a> &#124; None</code> | <code>None</code> | Called with the key's event. None: `key` returns a decorator. |
| <code>shift</code> | <code>bool</code> | <code>False</code> | Whether Shift must be held. |
| <code>ctrl</code> | <code>bool</code> | <code>False</code> | Whether Ctrl must be held. |
| <code>alt</code> | <code>bool</code> | <code>False</code> | Whether Alt must be held. |

</details>

Call `fn(ev)` when key `name` is pressed with exactly these modifiers.

---

[Previous: Logging](API-Logging) | [Next: Player actions](API-Player-actions)
