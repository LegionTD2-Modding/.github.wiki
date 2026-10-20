# Raw game access

Module `proleak.advanced`.

Raw access to the game, for what the event API does not cover.

`patch` needs the `actions` capability, so it works on local servers only, and refuses the
types of ProLeak and its mod loader. `type` hands out raw game classes and also works on local
servers only.
Names follow the game and change between game versions.

**Classes**

- [Patch](#patch)

**Functions**

- [patch](#patch-1)
- [type](#type)

## Patch

```python
Patch(token)
```

A Harmony patch owned by the plugin. Removed on unload or with [remove](API-Raw-game-access#remove).

### remove

```python
remove()
```

Remove the patch now.

## patch

```python
patch(target, pre=None, post=None)
```

Patch `"Namespace.Type:Method"` with a Python prefix and/or postfix.

`pre(instance, args)` may return False to skip the original; `post(instance, args,
result)` sees the return value.

## type

```python
type(name)
```

The .NET class `name` (for example `"Assets.Api.UnitApi"`), to call game APIs directly.

Local servers only; raises `NotAllowedHere` elsewhere.

---

[Previous: Plugin settings](API-Plugin-settings) | [Next: Server kinds](API-Server-kinds)
