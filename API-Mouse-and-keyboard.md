# Mouse and keyboard

Module `proleak.input`.

Mouse and keyboard hooks. Handlers observe; they cannot block the game's own input.

**Functions**

- [click](#click)
- [hover](#hover)
- [key](#key)

## click

```python
click(fn=None, button=0)
```

Call `fn(ev)` on mouse clicks (`button`: 0 left, 1 right). `ev` has screen and
world positions and `ev.unit`, a [Unit](API-World#unit) (None when no unit is under the
cursor).

## hover

```python
hover(fn)
```

Call `fn(ev)` when the cursor moves onto a unit (`ev.unit`).

## key

```python
key(name, fn=None, shift=False, ctrl=False, alt=False)
```

Call `fn(ev)` when key `name` (a Unity KeyCode name such as `"F"` or `"F5"`) is pressed
with exactly these modifiers.

---

[Previous: Logging](API-Logging) | [Next: Player actions](API-Player-actions)
