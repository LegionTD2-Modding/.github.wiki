# Background tasks

```python
from proleak import tasks
```

Background work that never blocks the game.

## Functions

| Returns | Function | Description |
|---|---|---|
| <code>concurrent.futures.Future</code> | <code><a href="#run_in_thread"><b>run_in_thread</b></a>(fn: Callable, *args, **kwargs)</code> | Run <code>fn(&#42;args,&nbsp;&#42;&#42;kwargs)</code> on a worker thread; returns a `concurrent.futures.Future`. |
| <code>None</code> | <code><a href="#call_soon_main"><b>call_soon_main</b></a>(fn: Callable, *args)</code> | Queue `fn(*args)` for the game's main thread at the next frame. |
| <code>concurrent.futures.Future</code> | <code><a href="#spawn"><b>spawn</b></a>(coro: Coroutine)</code> | Run a coroutine on ProLeak's shared asyncio loop; returns a `concurrent.futures.Future`. |

## Values

| Type | Value | Description |
|---|---|---|
| <code>asyncio.AbstractEventLoop</code> | <code><a href="#loop"><b>loop</b></a></code> <sub>read-only</sub> | ProLeak's shared asyncio loop, which [spawn](API-Background-tasks#spawn) runs on. |

## Function documentation

<a id="run_in_thread"></a>

### `run_in_thread`

<details class="api-signature" markdown="1">
<summary><code><b>run_in_thread</b>(fn, *args, **kwargs) -&gt; concurrent.futures.Future</code></summary>

```python
def run_in_thread(fn: Callable, *args, **kwargs) -> concurrent.futures.Future
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code>Callable</code> | required | The function to run on the worker thread. |
| <code>*args</code> |  | any number | Passed to `fn` as its positional arguments. |
| <code>**kwargs</code> |  | any keywords | Passed to `fn` as its keyword arguments. |

</details>

Run <code>fn(&#42;args,&nbsp;&#42;&#42;kwargs)</code> on a worker thread; returns a `concurrent.futures.Future`.

Pending work is cancelled when the plugin unloads, and running work receives
`PluginUnloaded`. Game objects are not safe here; hand results back with
[call_soon_main](API-Background-tasks#call_soon_main).

<a id="call_soon_main"></a>

### `call_soon_main`

<details class="api-signature" markdown="1">
<summary><code><b>call_soon_main</b>(fn, *args) -&gt; None</code></summary>

```python
def call_soon_main(fn: Callable, *args) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code>Callable</code> | required | The function to run on the main thread. |
| <code>*args</code> |  | any number | Passed to `fn` as its positional arguments. |

</details>

Queue `fn(*args)` for the game's main thread at the next frame. Safe from any thread.

<a id="spawn"></a>

### `spawn`

<details class="api-signature" markdown="1">
<summary><code><b>spawn</b>(coro) -&gt; concurrent.futures.Future</code></summary>

```python
def spawn(coro: Coroutine) -> concurrent.futures.Future
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>coro</code> | <code>Coroutine</code> | required | The coroutine to run, such as `fetch()` for an <code>async&nbsp;def&nbsp;fetch()</code>. |

</details>

Run a coroutine on ProLeak's shared asyncio loop; returns a `concurrent.futures.Future`.

The task is cancelled when the plugin unloads.

## Value documentation

<a id="loop"></a>

### `loop`

<div class="api-signature" markdown="1">

```python
loop: asyncio.AbstractEventLoop  # read-only
```

</div>

ProLeak's shared asyncio loop, which [spawn](API-Background-tasks#spawn) runs on. It runs on its own thread.

---

[Previous: API](API) | [Next: Camera](API-Camera)
