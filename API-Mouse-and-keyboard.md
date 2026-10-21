# Mouse and keyboard

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;input</code> |

Mouse and keyboard hooks. Handlers observe; they cannot block the game's own input.

## Functions

| Returns | Function | |
|---|---|---|
| <code>Callable</code> | <code><a href="#click"><b>click</b></a>(fn: <a href="API#handler">Handler</a> &#124; None = None, button: int = 0)</code> | Call `fn(ev)` on mouse clicks (`button`: 0 left, 1 right). |
| <code><a href="API#handler">Handler</a></code> | <code><a href="#hover"><b>hover</b></a>(fn: <a href="API#handler">Handler</a>)</code> | Call `fn(ev)` when the cursor moves onto a unit (`ev.unit`). |
| <code>Callable</code> | <code><a href="#key"><b>key</b></a>(name: str, fn: <a href="API#handler">Handler</a> &#124; None = None, shift: bool = False, ctrl: bool = False, alt: bool = False)</code> | Call `fn(ev)` when key `name` (a Unity KeyCode name such as `"F"` or `"F5"`) is pressed with exactly these modifiers. |

## Function documentation

<a id="click"></a>

### click

<pre><b>click</b>(fn: <a href="API#handler">Handler</a> | None = None, button: int = 0) -&gt; Callable</pre>

Call `fn(ev)` on mouse clicks (`button`: 0 left, 1 right). `ev` has screen and
world positions and `ev.unit`, a [Unit](API-World#unit-class) (None when no unit is under the
cursor).

<a id="hover"></a>

### hover

<pre><b>hover</b>(fn: <a href="API#handler">Handler</a>) -&gt; <a href="API#handler">Handler</a></pre>

Call `fn(ev)` when the cursor moves onto a unit (`ev.unit`).

<a id="key"></a>

### key

<pre><b>key</b>(name: str, fn: <a href="API#handler">Handler</a> | None = None, shift: bool = False, ctrl: bool = False, alt: bool = False) -&gt; Callable</pre>

Call `fn(ev)` when key `name` (a Unity KeyCode name such as `"F"` or `"F5"`) is pressed
with exactly these modifiers.

---

[Previous: Logging](API-Logging) | [Next: Player actions](API-Player-actions)
