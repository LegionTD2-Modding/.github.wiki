# Logging

Module `proleak.log`.

Unified logging. `from proleak import log` then `log.info("...")`.

Lines go to the BepInEx console, `ProLeak/logs/<plugin>.log`, the Mods menu log tab and
the event stream. `print` and the `logging` module end up in the same place.

**Classes**

- [Logger](#logger)

**Functions**

- [debug](#debug)
- [info](#info)
- [warning](#warning)
- [error](#error)
- [route_stdio](#route_stdio)

## debug

```python
debug(message)
```

Log at debug level as the calling plugin.

## info

```python
info(message)
```

Log at info level as the calling plugin.

## warning

```python
warning(message)
```

Log at warning level as the calling plugin.

## error

```python
error(message)
```

Log at error level as the calling plugin.

## Logger

```python
Logger(owner)
```

A logger bound to one plugin id (`ctx.log` in `on_load`).

### debug

```python
debug(message)
```

### info

```python
info(message)
```

### warning

```python
warning(message)
```

### error

```python
error(message)
```

## route_stdio

```python
route_stdio()
```

Send print() and the logging module to ProLeak's log.

---

[Previous: Game state](API-Game-state) | [Next: Mouse and keyboard](API-Mouse-and-keyboard)
