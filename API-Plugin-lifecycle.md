# Plugin lifecycle

```python
from proleak import plugins
```

The calling plugin's own lifecycle.

## Functions

| Returns | Function | Description |
|---|---|---|
| <code>str</code> | <code><a href="#current"><b>current</b></a>()</code> | Id of the calling plugin. |
| <code>None</code> | <code><a href="#reload"><b>reload</b></a>()</code> | Reload the calling plugin at the next frame boundary. |

## Function documentation

<a id="current"></a>

### `current`

<div class="api-signature" markdown="1">

```python
def current() -> str
```

</div>

Id of the calling plugin.

<a id="reload"></a>

### `reload`

<div class="api-signature" markdown="1">

```python
def reload() -> None
```

</div>

Reload the calling plugin at the next frame boundary. The current handler finishes first.

---

[Previous: Player actions](API-Player-actions) | [Next: Plugin settings](API-Plugin-settings)
