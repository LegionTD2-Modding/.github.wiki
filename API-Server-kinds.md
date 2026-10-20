# Server kinds

Module `proleak.server`.

What kind of server the game is connected to, and what that allows.

`server.kind` is one of `menu`, `official_ranked`, `official_casual`, `local`,
`unknown`. Capabilities: `observe` (always); `actions`, `cosmetics.modify` and
`raw.access` (local only).

## allows

```python
allows(capability)
```

True when `capability` is allowed on the current server.

## require

```python
require(capability)
```

Raise `NotAllowedHere` unless `capability` is allowed on the current server.

---

[Previous: Raw game access](API-Raw-game-access) | [Next: Sounds](API-Sounds)
