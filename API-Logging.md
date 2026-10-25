# Logging

```python
from proleak import log
```

Unified logging. <code>from&nbsp;proleak&nbsp;import&nbsp;log</code> then `log.info("...")`.

Lines go to the BepInEx console, `ProLeak/logs/<plugin>.log`, the Mods menu log tab and
the event stream. `print` and the `logging` module end up in the same place.

[Classes](#classes) | [Functions](#functions)

## Classes

| Class | Description |
|---|---|
| <code><a href="#logger-class"><b>Logger</b></a></code> | A logger bound to one plugin id (`ctx.log` in `on_load`). |

<a id="logger-class"></a>

<div class="api-signature" markdown="1">

```python
# A logger bound to one plugin id (ctx.log in on_load).
class Logger
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
def on_load(ctx):
    ctx.log.info(f"loaded from {ctx.dir}")
```

</details>

| Method | Returns | Description |
|---|---|---|
| <code><a href="#logger-debug"><b>debug</b></a>(message: object)</code> | <code>None</code> | Log at debug level as this logger's plugin. |
| <code><a href="#logger-info"><b>info</b></a>(message: object)</code> | <code>None</code> | Log at info level as this logger's plugin. |
| <code><a href="#logger-warning"><b>warning</b></a>(message: object)</code> | <code>None</code> | Log at warning level as this logger's plugin. |
| <code><a href="#logger-error"><b>error</b></a>(message: object)</code> | <code>None</code> | Log at error level as this logger's plugin. |

<a id="logger-debug"></a>

<div class="api-signature" markdown="1">

```python
# Log at debug level as this logger's plugin.
def debug(message: object) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>message</code> | <code>object</code> | required | What to log; a value other than a string is logged as `str(message)`. |

</details>

---

<a id="logger-info"></a>

<div class="api-signature" markdown="1">

```python
# Log at info level as this logger's plugin.
def info(message: object) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>message</code> | <code>object</code> | required | What to log; a value other than a string is logged as `str(message)`. |

</details>

---

<a id="logger-warning"></a>

<div class="api-signature" markdown="1">

```python
# Log at warning level as this logger's plugin.
def warning(message: object) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>message</code> | <code>object</code> | required | What to log; a value other than a string is logged as `str(message)`. |

</details>

---

<a id="logger-error"></a>

<div class="api-signature" markdown="1">

```python
# Log at error level as this logger's plugin.
def error(message: object) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>message</code> | <code>object</code> | required | What to log; a value other than a string is logged as `str(message)`. |

</details>

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#debug"><b>debug</b></a>(message: object)</code> | <code>None</code> | Log at debug level as the calling plugin. |
| <code><a href="#info"><b>info</b></a>(message: object)</code> | <code>None</code> | Log at info level as the calling plugin. |
| <code><a href="#warning"><b>warning</b></a>(message: object)</code> | <code>None</code> | Log at warning level as the calling plugin. |
| <code><a href="#error"><b>error</b></a>(message: object)</code> | <code>None</code> | Log at error level as the calling plugin. |
| <code><a href="#route_stdio"><b>route_stdio</b></a>()</code> | <code>None</code> | Send print() and the logging module to ProLeak's log. |

<a id="debug"></a>

<div class="api-signature" markdown="1">

```python
# Log at debug level as the calling plugin.
def debug(message: object) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>message</code> | <code>object</code> | required | What to log; a value other than a string is logged as `str(message)`. |

</details>

---

<a id="info"></a>

<div class="api-signature" markdown="1">

```python
# Log at info level as the calling plugin.
def info(message: object) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>message</code> | <code>object</code> | required | What to log; a value other than a string is logged as `str(message)`. |

</details>

---

<a id="warning"></a>

<div class="api-signature" markdown="1">

```python
# Log at warning level as the calling plugin.
def warning(message: object) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>message</code> | <code>object</code> | required | What to log; a value other than a string is logged as `str(message)`. |

</details>

---

<a id="error"></a>

<div class="api-signature" markdown="1">

```python
# Log at error level as the calling plugin.
def error(message: object) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>message</code> | <code>object</code> | required | What to log; a value other than a string is logged as `str(message)`. |

</details>

---

<a id="route_stdio"></a>

<div class="api-signature" markdown="1">

```python
# Send print() and the logging module to ProLeak's log.
def route_stdio() -> None
```

</div>

---

[Previous: Game state](API-Game-state) | [Next: Mouse and keyboard](API-Mouse-and-keyboard)
