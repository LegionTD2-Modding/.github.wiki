# Timers

```python
from proleak import timers
```

Timers driven by the game's frame loop. All callbacks run on the main thread.

## Classes

| Class | Description |
|---|---|
| <code><a href="#timer-class"><b>Timer</b></a></code> | Handle returned by [every](API-Timers#every), [after](API-Timers#after) and [on_frame](API-Timers#on_frame). |

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#every"><b>every</b></a>(seconds: float, fn: Callable[[], None] &#124; None = None)</code> | <code><a href="#timer-class">Timer</a> &#124; Callable</code> | Calls `fn` every `seconds`. |
| <code><a href="#after"><b>after</b></a>(seconds: float, fn: Callable[[], None] &#124; None = None)</code> | <code><a href="#timer-class">Timer</a> &#124; Callable</code> | Calls `fn` once, `seconds` from now. |
| <code><a href="#on_frame"><b>on_frame</b></a>(fn: Callable[[], None])</code> | <code><a href="#timer-class">Timer</a></code> | Call `fn` once per frame. |

## Function documentation

<a id="every"></a>

<div class="api-signature" markdown="1">

```python
# Calls fn every seconds.
def every(seconds: float, fn: Callable[[], None] | None = None) -> Timer | Callable
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

Called with `fn`, it returns the [Timer](API-Timers#timer-class). Used as a decorator
(`@timers.every(5)`), it starts the timer and leaves the function as it is.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>seconds</code> | <code>float</code> | required | The time between two calls, in seconds; the first call comes `seconds` from now. |
| <code>fn</code> | <code>Callable[[], None] &#124; None</code> | <code>None</code> | The function to call, without arguments. None: `every` returns a decorator. |

</details>

<a id="after"></a>

<div class="api-signature" markdown="1">

```python
# Calls fn once, seconds from now.
def after(seconds: float, fn: Callable[[], None] | None = None) -> Timer | Callable
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

Called with `fn`, it returns the [Timer](API-Timers#timer-class); used as a decorator, it
starts the timer and leaves the function as it is.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>seconds</code> | <code>float</code> | required | How long from now to call it, in seconds. |
| <code>fn</code> | <code>Callable[[], None] &#124; None</code> | <code>None</code> | The function to call, without arguments. None: `after` returns a decorator. |

</details>

<a id="on_frame"></a>

<div class="api-signature" markdown="1">

```python
# Call fn once per frame. Keep it short: it shares the frame with the game.
def on_frame(fn: Callable[[], None]) -> Timer
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code>Callable[[], None]</code> | required | The function to call each frame, without arguments. |

</details>

<a id="timer-class"></a>

<div class="api-signature" markdown="1">

```python
# Handle returned by every, after and on_frame.
class Timer
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#timer-owner"><b>owner</b></a></code> | <code>str</code> | The id of the plugin that started it. |
| <code><a href="#timer-fn"><b>fn</b></a></code> | <code>Callable[[], None]</code> | The function it calls. |
| <code><a href="#timer-interval"><b>interval</b></a></code> | <code>float &#124; None</code> | Seconds between calls; None for a timer that calls once or every frame. |
| <code><a href="#timer-cancelled"><b>cancelled</b></a></code> | <code>bool</code> | True once it was cancelled or, for a timer that calls once, once it ran. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#timer-cancel"><b>cancel</b></a>()</code> | <code>None</code> | Stop the timer. |

### Property documentation

<a id="timer-owner"></a>

<div class="api-signature" markdown="1">

```python
# The id of the plugin that started it.
owner: str
```

</div>

<a id="timer-fn"></a>

<div class="api-signature" markdown="1">

```python
# The function it calls.
fn: Callable[[], None]
```

</div>

<a id="timer-interval"></a>

<div class="api-signature" markdown="1">

```python
# Seconds between calls; None for a timer that calls once or every frame.
interval: float | None
```

</div>

<a id="timer-cancelled"></a>

<div class="api-signature" markdown="1">

```python
# True once it was cancelled or, for a timer that calls once, once it ran.
cancelled: bool
```

</div>

### Method documentation

<a id="timer-cancel"></a>

<div class="api-signature" markdown="1">

```python
# Stop the timer. Safe to call twice.
def cancel() -> None
```

</div>

---

[Previous: Sounds](API-Sounds) | [Next: User interface](API-User-interface)
