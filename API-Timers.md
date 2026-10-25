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

| Returns | Function | Description |
|---|---|---|
| <code><a href="#timer-class">Timer</a> &#124; Callable</code> | <code><a href="#every"><b>every</b></a>(seconds: float, fn: Callable[[], None] &#124; None = None)</code> | Calls `fn` every `seconds`. |
| <code><a href="#timer-class">Timer</a> &#124; Callable</code> | <code><a href="#after"><b>after</b></a>(seconds: float, fn: Callable[[], None] &#124; None = None)</code> | Calls `fn` once, `seconds` from now. |
| <code><a href="#timer-class">Timer</a></code> | <code><a href="#on_frame"><b>on_frame</b></a>(fn: Callable[[], None])</code> | Call `fn` once per frame. |

## Function documentation

<a id="every"></a>

### `every`

<details class="api-signature" markdown="1">
<summary><code><b>every</b>(seconds, fn) -&gt; Timer | Callable</code></summary>

```python
def every(seconds: float, fn: Callable[[], None] | None = None) -> Timer | Callable
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>seconds</code> | <code>float</code> | required | The time between two calls, in seconds; the first call comes `seconds` from now. |
| <code>fn</code> | <code>Callable[[], None] &#124; None</code> | <code>None</code> | The function to call, without arguments. None: `every` returns a decorator. |

</details>

Calls `fn` every `seconds`.

Called with `fn`, it returns the [Timer](API-Timers#timer-class). Used as a decorator
(`@timers.every(5)`), it starts the timer and leaves the function as it is.

<a id="after"></a>

### `after`

<details class="api-signature" markdown="1">
<summary><code><b>after</b>(seconds, fn) -&gt; Timer | Callable</code></summary>

```python
def after(seconds: float, fn: Callable[[], None] | None = None) -> Timer | Callable
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>seconds</code> | <code>float</code> | required | How long from now to call it, in seconds. |
| <code>fn</code> | <code>Callable[[], None] &#124; None</code> | <code>None</code> | The function to call, without arguments. None: `after` returns a decorator. |

</details>

Calls `fn` once, `seconds` from now.

Called with `fn`, it returns the [Timer](API-Timers#timer-class); used as a decorator, it
starts the timer and leaves the function as it is.

<a id="on_frame"></a>

### `on_frame`

<details class="api-signature" markdown="1">
<summary><code><b>on_frame</b>(fn) -&gt; Timer</code></summary>

```python
def on_frame(fn: Callable[[], None]) -> Timer
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code>Callable[[], None]</code> | required | The function to call each frame, without arguments. |

</details>

Call `fn` once per frame. Keep it short: it shares the frame with the game.

<a id="timer-class"></a>

## Timer class

Handle returned by [every](API-Timers#every), [after](API-Timers#after) and [on_frame](API-Timers#on_frame).

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#timer-owner"><b>owner</b></a></code> | The id of the plugin that started it. |
| <code>Callable[[], None]</code> | <code><a href="#timer-fn"><b>fn</b></a></code> | The function it calls. |
| <code>float &#124; None</code> | <code><a href="#timer-interval"><b>interval</b></a></code> | Seconds between calls; None for a timer that calls once or every frame. |
| <code>bool</code> | <code><a href="#timer-cancelled"><b>cancelled</b></a></code> | True once it was cancelled or, for a timer that calls once, once it ran. |

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#timer-cancel"><b>cancel</b></a>()</code> | Stop the timer. |

### Property documentation

<a id="timer-owner"></a>

#### `owner`

<div class="api-signature" markdown="1">

```python
owner: str
```

</div>

The id of the plugin that started it.

<a id="timer-fn"></a>

#### `fn`

<div class="api-signature" markdown="1">

```python
fn: Callable[[], None]
```

</div>

The function it calls.

<a id="timer-interval"></a>

#### `interval`

<div class="api-signature" markdown="1">

```python
interval: float | None
```

</div>

Seconds between calls; None for a timer that calls once or every frame.

<a id="timer-cancelled"></a>

#### `cancelled`

<div class="api-signature" markdown="1">

```python
cancelled: bool
```

</div>

True once it was cancelled or, for a timer that calls once, once it ran.

### Method documentation

<a id="timer-cancel"></a>

#### `cancel`

<div class="api-signature" markdown="1">

```python
def cancel() -> None
```

</div>

Stop the timer. Safe to call twice.

---

[Previous: Sounds](API-Sounds) | [Next: User interface](API-User-interface)
