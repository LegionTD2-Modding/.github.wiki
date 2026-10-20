# Background tasks

Module `proleak.tasks`.

Background work that never blocks the game.

**Contents**

- [run_in_thread](#run_in_thread)
- [call_soon_main](#call_soon_main)
- [spawn](#spawn)

## run_in_thread

```python
run_in_thread(fn, *args, **kwargs)
```

Run `fn(*args, **kwargs)` on a worker thread; returns a `concurrent.futures.Future`.

Pending work is cancelled when the plugin unloads, and running work receives
`PluginUnloaded`. Game objects are not safe here; hand results back with
[call_soon_main](API-Background-tasks#call_soon_main).

## call_soon_main

```python
call_soon_main(fn, *args)
```

Queue `fn(*args)` for the game's main thread at the next frame. Safe from any thread.

## spawn

```python
spawn(coro)
```

Run a coroutine on ProLeak's shared asyncio loop; returns a `concurrent.futures.Future`.

The task is cancelled when the plugin unloads.

---

[Previous: Sounds](API-Sounds) | [Next: Timers](API-Timers)
