# Background tasks

```python
from proleak import tasks
```

Background work that never blocks the game.

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#run_in_thread"><b>run_in_thread</b></a>(fn: Callable, *args, **kwargs)</code> | <code>concurrent.futures.Future</code> | Run <code>fn(&#42;args,&nbsp;&#42;&#42;kwargs)</code> on a worker thread; returns a `concurrent.futures.Future`. |
| <code><a href="#call_soon_main"><b>call_soon_main</b></a>(fn: Callable, *args)</code> | <code>None</code> | Queue `fn(*args)` for the game's main thread at the next frame. |
| <code><a href="#spawn"><b>spawn</b></a>(coro: Coroutine)</code> | <code>concurrent.futures.Future</code> | Run a coroutine on ProLeak's shared asyncio loop; returns a `concurrent.futures.Future`. |

## Values

| Value | Type | Description |
|---|---|---|
| <code><a href="#loop"><b>loop</b></a></code> <sub>read-only</sub> | <code>asyncio.AbstractEventLoop</code> | ProLeak's shared asyncio loop, which [spawn](API-Background-tasks#spawn) runs on. |

## Function documentation

<a id="run_in_thread"></a>

<div class="api-signature" markdown="1">

```python
# Run fn(*args, **kwargs) on a worker thread; returns a
# concurrent.futures.Future.
def run_in_thread(fn: Callable, *args, **kwargs) -> concurrent.futures.Future
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

Pending work is cancelled when the plugin unloads, and running work receives
`PluginUnloaded`. Game objects are not safe here; hand results back with
[call_soon_main](API-Background-tasks#call_soon_main).

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code>Callable</code> | required | The function to run on the worker thread. |
| <code>*args</code> |  | any number | Passed to `fn` as its positional arguments. |
| <code>**kwargs</code> |  | any keywords | Passed to `fn` as its keyword arguments. |

</details>

<a id="call_soon_main"></a>

<div class="api-signature" markdown="1">

```python
# Queue fn(*args) for the game's main thread at the next frame. Safe from
# any thread.
def call_soon_main(fn: Callable, *args) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code>Callable</code> | required | The function to run on the main thread. |
| <code>*args</code> |  | any number | Passed to `fn` as its positional arguments. |

</details>

<a id="spawn"></a>

<div class="api-signature" markdown="1">

```python
# Run a coroutine on ProLeak's shared asyncio loop; returns a
# concurrent.futures.Future.
def spawn(coro: Coroutine) -> concurrent.futures.Future
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

The task is cancelled when the plugin unloads.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>coro</code> | <code>Coroutine</code> | required | The coroutine to run, such as `fetch()` for an <code>async&nbsp;def&nbsp;fetch()</code>. |

</details>

## Value documentation

<a id="loop"></a>

<div class="api-signature" markdown="1">

```python
# ProLeak's shared asyncio loop, which spawn runs on. It runs on its own
# thread.
loop: asyncio.AbstractEventLoop  # read-only
```

</div>

---

[Previous: API](API) | [Next: Camera](API-Camera)
