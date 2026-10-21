# Timers

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;timers</code> |

Timers driven by the game's frame loop. All callbacks run on the main thread.

## Classes

| Class | |
|---|---|
| <code><a href="#timer-class"><b>Timer</b></a></code> | Handle returned by [every](API-Timers#every), [after](API-Timers#after) and [on_frame](API-Timers#on_frame). |

## Functions

| Returns | Function | |
|---|---|---|
| <code><a href="#timer-class">Timer</a> &#124; Callable</code> | <code><a href="#every"><b>every</b></a>(seconds: float, fn: Callable[[], None] &#124; None = None)</code> | Calls `fn` every `seconds`. |
| <code><a href="#timer-class">Timer</a> &#124; Callable</code> | <code><a href="#after"><b>after</b></a>(seconds: float, fn: Callable[[], None] &#124; None = None)</code> | Calls `fn` once, `seconds` from now. |
| <code><a href="#timer-class">Timer</a></code> | <code><a href="#on_frame"><b>on_frame</b></a>(fn: Callable[[], None])</code> | Call `fn` once per frame. |

## Function documentation

<a id="every"></a>

### every

<pre><b>every</b>(seconds: float, fn: Callable[[], None] | None = None) -&gt; <a href="#timer-class">Timer</a> | Callable</pre>

Calls `fn` every `seconds`.

Called with `fn`, it returns the [Timer](API-Timers#timer-class). Used as a decorator
(`@timers.every(5)`), it starts the timer and leaves the function as it is.

<a id="after"></a>

### after

<pre><b>after</b>(seconds: float, fn: Callable[[], None] | None = None) -&gt; <a href="#timer-class">Timer</a> | Callable</pre>

Calls `fn` once, `seconds` from now.

Called with `fn`, it returns the [Timer](API-Timers#timer-class); used as a decorator, it
starts the timer and leaves the function as it is.

<a id="on_frame"></a>

### on_frame

<pre><b>on_frame</b>(fn: Callable[[], None]) -&gt; <a href="#timer-class">Timer</a></pre>

Call `fn` once per frame. Keep it short: it shares the frame with the game.

<a id="timer-class"></a>

## Timer class

Handle returned by [every](API-Timers#every), [after](API-Timers#after) and [on_frame](API-Timers#on_frame).

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#timer-owner"><b>owner</b></a></code> | The id of the plugin that started it. |
| <code>Callable[[], None]</code> | <code><a href="#timer-fn"><b>fn</b></a></code> | The function it calls. |
| <code>float &#124; None</code> | <code><a href="#timer-interval"><b>interval</b></a></code> | Seconds between calls; None for a timer that calls once or every frame. |
| <code>bool</code> | <code><a href="#timer-cancelled"><b>cancelled</b></a></code> | True once it was cancelled or, for a timer that calls once, once it ran. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#timer-cancel"><b>cancel</b></a>()</code> | Stop the timer. |

### Property documentation

<a id="timer-owner"></a>

#### owner

<pre><b>owner</b>: str</pre>

The id of the plugin that started it.

<a id="timer-fn"></a>

#### fn

<pre><b>fn</b>: Callable[[], None]</pre>

The function it calls.

<a id="timer-interval"></a>

#### interval

<pre><b>interval</b>: float | None</pre>

Seconds between calls; None for a timer that calls once or every frame.

<a id="timer-cancelled"></a>

#### cancelled

<pre><b>cancelled</b>: bool</pre>

True once it was cancelled or, for a timer that calls once, once it ran.

### Method documentation

<a id="timer-cancel"></a>

#### cancel

<pre><b>cancel</b>() -&gt; None</pre>

Stop the timer. Safe to call twice.

---

[Previous: Sounds](API-Sounds) | [Next: User interface](API-User-interface)
