# Errors

Module `proleak.errors`.

Exceptions raised by the ProLeak API.

<details>
<summary>Exceptions and functions (19)</summary>

**Exceptions**

- [ProLeakError](#proleakerror)
- [ReadOnlyField](#readonlyfield)
- [NotCancellable](#notcancellable)
- [FieldTypeError](#fieldtypeerror)
- [EventExpired](#eventexpired)
- [NotAllowedHere](#notallowedhere)
- [UnknownEvent](#unknownevent)
- [EventUnavailable](#eventunavailable)
- [FeatureUnavailable](#featureunavailable)
- [ActionUnavailable](#actionunavailable)
- [AdvancedUnavailable](#advancedunavailable)
- [PostOnlyEvent](#postonlyevent)
- [WrongThread](#wrongthread)
- [BlockingCallOnMainThread](#blockingcallonmainthread)
- [PluginTimeout](#plugintimeout)
- [ModeError](#modeerror)
- [UnitGone](#unitgone)
- [PluginUnloaded](#pluginunloaded)

**Functions**

- [mapped](#mapped)

</details>

## ProLeakError

Base class of ProLeak API errors.

## ReadOnlyField

The field cannot be written (not editable, or a post handler).

## NotCancellable

The event cannot be cancelled (not cancellable, or a post handler).

## FieldTypeError

The value has the wrong type or range for the field.

## EventExpired

The event was used after its dispatch ended. Keep values, not events.

## NotAllowedHere

The current server kind does not allow this capability.

## UnknownEvent

No event has this name.

## EventUnavailable

The event exists but its game hook did not resolve on this game version.

## FeatureUnavailable

A ProLeak feature is off on this game version: what it uses changed in the game.

The player can run it anyway from Mods > Advanced > Game version.

## ActionUnavailable

The player action's game calls changed on this game version.

## AdvancedUnavailable

The game type an advanced call names changed on this game version.

## PostOnlyEvent

The event is raised after the game acts only; it has no `pre=True` phase.

## WrongThread

This API must be called from the game's main thread.

## BlockingCallOnMainThread

A blocking call was made from a main-thread handler. Use proleak.tasks.

## PluginTimeout

Raised into a handler that ran past its budget.

Derives from BaseException so `except Exception` cannot swallow it.

## ModeError

A game mode cannot start; the message says why.

## UnitGone

The unit died, or its id now belongs to another unit. Ask `world.unit(id)` again.

## PluginUnloaded

Raised into a plugin's worker threads when the plugin unloads.

## mapped

```python
mapped()
```

Translate exceptions coming from the C# side into ProLeak exceptions.

---

[Previous: Chat](API-Chat) | [Next: Game data](API-Game-data)
