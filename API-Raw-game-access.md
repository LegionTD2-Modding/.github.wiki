# Raw game access

Module `proleak.advanced`.

Raw access to the game, for what the event API does not cover.

`patch` needs the `actions` capability and refuses cosmetic and ProLeak types outside
local servers. `type` hands out raw game classes, so it works on local servers only.
Names follow the game and change between game versions.

**Contents**

- [Patch](#patch)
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

[Previous: Player actions](API-Player-actions) | [Next: Camera](API-Camera)
