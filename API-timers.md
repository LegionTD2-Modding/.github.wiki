# proleak.timers

Timers driven by the game's frame loop. All callbacks run on the main thread.

## Timer

```python
Timer(owner, fn, interval)
```

Handle returned by [every](API-timers#every), [after](API-timers#after) and [on_frame](API-timers#on_frame).

### cancel

```python
cancel()
```

Stop the timer. Safe to call twice.

## every

```python
every(seconds, fn=None)
```

Call `fn` every `seconds` (decorator or call). Returns the [Timer](API-timers#timer) when called.

## after

```python
after(seconds, fn=None)
```

Call `fn` once after `seconds` (decorator or call).

## on_frame

```python
on_frame(fn)
```

Call `fn` once per frame. Keep it short: it shares the frame with the game.
