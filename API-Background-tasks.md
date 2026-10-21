# Background tasks

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;tasks</code> |

Background work that never blocks the game.

## Functions

| Returns | Function | |
|---|---|---|
| <code>concurrent.futures.Future</code> | <code><a href="#run_in_thread"><b>run_in_thread</b></a>(fn: Callable, *args, **kwargs)</code> | Run <code>fn(&#42;args,&nbsp;&#42;&#42;kwargs)</code> on a worker thread; returns a `concurrent.futures.Future`. |
| <code>None</code> | <code><a href="#call_soon_main"><b>call_soon_main</b></a>(fn: Callable, *args)</code> | Queue `fn(*args)` for the game's main thread at the next frame. |
| <code>concurrent.futures.Future</code> | <code><a href="#spawn"><b>spawn</b></a>(coro: Coroutine)</code> | Run a coroutine on ProLeak's shared asyncio loop; returns a `concurrent.futures.Future`. |

## Values

| Type | Value | |
|---|---|---|
| <code>asyncio.AbstractEventLoop</code> | <code><a href="#loop"><b>loop</b></a></code> <sub>read-only</sub> | ProLeak's shared asyncio loop, which [spawn](API-Background-tasks#spawn) runs on. |

## Function documentation

<a id="run_in_thread"></a>

### run_in_thread

<pre><b>run_in_thread</b>(fn: Callable, *args, **kwargs) -&gt; concurrent.futures.Future</pre>

Run <code>fn(&#42;args,&nbsp;&#42;&#42;kwargs)</code> on a worker thread; returns a `concurrent.futures.Future`.

Pending work is cancelled when the plugin unloads, and running work receives
`PluginUnloaded`. Game objects are not safe here; hand results back with
[call_soon_main](API-Background-tasks#call_soon_main).

<a id="call_soon_main"></a>

### call_soon_main

<pre><b>call_soon_main</b>(fn: Callable, *args) -&gt; None</pre>

Queue `fn(*args)` for the game's main thread at the next frame. Safe from any thread.

<a id="spawn"></a>

### spawn

<pre><b>spawn</b>(coro: Coroutine) -&gt; concurrent.futures.Future</pre>

Run a coroutine on ProLeak's shared asyncio loop; returns a `concurrent.futures.Future`.

The task is cancelled when the plugin unloads.

## Value documentation

<a id="loop"></a>

### loop

<pre><b>loop</b>: asyncio.AbstractEventLoop [read-only]</pre>

ProLeak's shared asyncio loop, which [spawn](API-Background-tasks#spawn) runs on. It runs on its own thread.

---

[Previous: API](API) | [Next: Camera](API-Camera)
