# Plugin lifecycle

```python
from proleak import plugins
```

The calling plugin's own lifecycle.

[Functions](#functions)

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#current"><b>current</b></a>()</code> | <code>str</code> | Id of the calling plugin. |
| <code><a href="#reload"><b>reload</b></a>()</code> | <code>None</code> | Reload the calling plugin at the next frame boundary. |

<a id="current"></a>

<div class="api-signature" markdown="1">

```python
# Id of the calling plugin.
def current() -> str
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import log, plugins

log.info(f"{plugins.current()} is loading")
```

</details>

---

<a id="reload"></a>

<div class="api-signature" markdown="1">

```python
# Reload the calling plugin at the next frame boundary. The current handler
# finishes first.
def reload() -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import chat, plugins

@chat.command("reload-me")
def again(cmd):
    plugins.reload()
```

</details>

---

[Previous: Player actions](API-Player-actions) | [Next: Plugin settings](API-Plugin-settings)
