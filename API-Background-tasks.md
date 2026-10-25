# Background tasks

```python
from proleak import tasks
```

Background work that never blocks the game.

[Functions](#functions) | [Values](#values)

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#run_in_thread"><b>run_in_thread</b></a>(fn: Callable, *args, **kwargs)</code> | <code>concurrent.futures.Future</code> | Run <code>fn(&#42;args,&nbsp;&#42;&#42;kwargs)</code> on a worker thread; returns a `concurrent.futures.Future`. |
| <code><a href="#call_soon_main"><b>call_soon_main</b></a>(fn: Callable, *args)</code> | <code>None</code> | Queue `fn(*args)` for the game's main thread at the next frame. |
| <code><a href="#spawn"><b>spawn</b></a>(coro: Coroutine)</code> | <code>concurrent.futures.Future</code> | Run a coroutine on ProLeak's shared asyncio loop; returns a `concurrent.futures.Future`. |

<a id="run_in_thread"></a>

<div class="api-signature" markdown="1">

```python
# Run fn(*args, **kwargs) on a worker thread; returns a
# concurrent.futures.Future.
def run_in_thread(fn: Callable, *args, **kwargs) -> concurrent.futures.Future
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

Pending work is cancelled when the plugin unloads, and running work receives
`PluginUnloaded`. Game objects are not safe here; hand results back with
[call_soon_main](API-Background-tasks#call_soon_main).

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code>Callable</code> | required | The function to run on the worker thread. |
| <code>*args</code> |  | any number | Passed to `fn` as its positional arguments. |
| <code>**kwargs</code> |  | any keywords | Passed to `fn` as its keyword arguments. |

```python
import urllib.request

from proleak import chat, tasks

def fetch(url):
    with urllib.request.urlopen(url, timeout=10) as reply:
        text = reply.read().decode()
    tasks.call_soon_main(chat.say, text)    # game calls on the main thread only

@chat.command("motd")
def motd(cmd):
    tasks.run_in_thread(fetch, "https://example.com/motd.txt")
```

</details>

---

<a id="call_soon_main"></a>

<div class="api-signature" markdown="1">

```python
# Queue fn(*args) for the game's main thread at the next frame. Safe from
# any thread.
def call_soon_main(fn: Callable, *args) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code>Callable</code> | required | The function to run on the main thread. |
| <code>*args</code> |  | any number | Passed to `fn` as its positional arguments. |

```python
from proleak import tasks, ui

def crunch(numbers):
    total = sum(n * n for n in numbers)
    tasks.call_soon_main(ui.toast, f"done: {total}")

tasks.run_in_thread(crunch, range(10_000_000))
```

</details>

---

<a id="spawn"></a>

<div class="api-signature" markdown="1">

```python
# Run a coroutine on ProLeak's shared asyncio loop; returns a
# concurrent.futures.Future.
def spawn(coro: Coroutine) -> concurrent.futures.Future
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

The task is cancelled when the plugin unloads.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>coro</code> | <code>Coroutine</code> | required | The coroutine to run, such as `fetch()` for an <code>async&nbsp;def&nbsp;fetch()</code>. |

```python
import asyncio

from proleak import tasks, ui

async def countdown(seconds):
    for left in range(seconds, 0, -1):
        tasks.call_soon_main(ui.toast, str(left), "", 1)
        await asyncio.sleep(1)

tasks.spawn(countdown(5))
```

</details>

## Values

| Value | Type | Description |
|---|---|---|
| <a id="loop"></a><code><b>loop</b></code> <sub>read-only</sub> | <code>asyncio.AbstractEventLoop</code> | ProLeak's shared asyncio loop, which [spawn](API-Background-tasks#spawn) runs on. It runs on its own thread. |

---

[Previous: API](API) | [Next: Camera](API-Camera)
