# Errors

```python
from proleak import errors
```

Exceptions raised by the ProLeak API.

## Exceptions

| Exception | Description |
|---|---|
| <code><a href="#proleakerror-class"><b>ProLeakError</b></a></code> | Base class of ProLeak API errors. |
| <code><a href="#readonlyfield-class"><b>ReadOnlyField</b></a></code> | The field cannot be written (not editable, or a post handler). |
| <code><a href="#notcancellable-class"><b>NotCancellable</b></a></code> | The event cannot be cancelled (not cancellable, or a post handler). |
| <code><a href="#fieldtypeerror-class"><b>FieldTypeError</b></a></code> | The value has the wrong type or range for the field. |
| <code><a href="#eventexpired-class"><b>EventExpired</b></a></code> | The event was used after its dispatch ended. |
| <code><a href="#notallowedhere-class"><b>NotAllowedHere</b></a></code> | The current server kind does not allow this capability. |
| <code><a href="#unknownevent-class"><b>UnknownEvent</b></a></code> | No event has this name. |
| <code><a href="#eventunavailable-class"><b>EventUnavailable</b></a></code> | The event exists but its game hook did not resolve on this game version. |
| <code><a href="#featureunavailable-class"><b>FeatureUnavailable</b></a></code> | A ProLeak feature is off on this game version: what it uses changed in the game. |
| <code><a href="#actionunavailable-class"><b>ActionUnavailable</b></a></code> | The player action's game calls changed on this game version. |
| <code><a href="#advancedunavailable-class"><b>AdvancedUnavailable</b></a></code> | The game type an advanced call names changed on this game version. |
| <code><a href="#postonlyevent-class"><b>PostOnlyEvent</b></a></code> | The event is raised after the game acts only; it has no `pre=True` phase. |
| <code><a href="#wrongthread-class"><b>WrongThread</b></a></code> | This API must be called from the game's main thread. |
| <code><a href="#blockingcallonmainthread-class"><b>BlockingCallOnMainThread</b></a></code> | A blocking call was made from a main-thread handler. |
| <code><a href="#plugintimeout-class"><b>PluginTimeout</b></a></code> | Raised into a handler that ran past its budget. |
| <code><a href="#modeerror-class"><b>ModeError</b></a></code> | A game mode cannot start; the message says why. |
| <code><a href="#unitgone-class"><b>UnitGone</b></a></code> | The unit died, or its id now belongs to another unit. |
| <code><a href="#pluginunloaded-class"><b>PluginUnloaded</b></a></code> | Raised into a plugin's worker threads when the plugin unloads. |

## Functions

| Returns | Function | Description |
|---|---|---|
| <code>Iterator[None]</code> | <code><a href="#mapped"><b>mapped</b></a>()</code> | A `with` block in which an exception from the game's .NET side becomes the matching ProLeak one. |

## Function documentation

<a id="mapped"></a>

### `mapped`

<div class="api-signature" markdown="1">

```python
def mapped() -> Iterator[None]
```

</div>

A `with` block in which an exception from the game's .NET side becomes the matching ProLeak one.

Wrap direct calls into game classes from [type](API-Raw-game-access#type) in it.

<a id="proleakerror-class"></a>

## ProLeakError class

Base class of ProLeak API errors.

Inherits <code>Exception</code>.

<a id="readonlyfield-class"></a>

## ReadOnlyField class

The field cannot be written (not editable, or a post handler).

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>AttributeError</code>.

<a id="notcancellable-class"></a>

## NotCancellable class

The event cannot be cancelled (not cancellable, or a post handler).

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>.

<a id="fieldtypeerror-class"></a>

## FieldTypeError class

The value has the wrong type or range for the field.

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>TypeError</code>.

<a id="eventexpired-class"></a>

## EventExpired class

The event was used after its dispatch ended. Keep values, not events.

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>.

<a id="notallowedhere-class"></a>

## NotAllowedHere class

The current server kind does not allow this capability.

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>PermissionError</code>.

<a id="unknownevent-class"></a>

## UnknownEvent class

No event has this name.

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>LookupError</code>.

<a id="eventunavailable-class"></a>

## EventUnavailable class

The event exists but its game hook did not resolve on this game version.

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>.

<a id="featureunavailable-class"></a>

## FeatureUnavailable class

A ProLeak feature is off on this game version: what it uses changed in the game.

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>.

### Detailed description

The player can run it anyway from <code>Mods&nbsp;&gt;&nbsp;Advanced&nbsp;&gt;&nbsp;Game&nbsp;version</code>.

<a id="actionunavailable-class"></a>

## ActionUnavailable class

The player action's game calls changed on this game version.

Inherits <code><a href="#featureunavailable-class">FeatureUnavailable</a></code>.

<a id="advancedunavailable-class"></a>

## AdvancedUnavailable class

The game type an advanced call names changed on this game version.

Inherits <code><a href="#featureunavailable-class">FeatureUnavailable</a></code>.

<a id="postonlyevent-class"></a>

## PostOnlyEvent class

The event is raised after the game acts only; it has no `pre=True` phase.

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>ValueError</code>.

<a id="wrongthread-class"></a>

## WrongThread class

This API must be called from the game's main thread.

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>RuntimeError</code>.

<a id="blockingcallonmainthread-class"></a>

## BlockingCallOnMainThread class

A blocking call was made from a main-thread handler. Use proleak.tasks.

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>RuntimeError</code>.

<a id="plugintimeout-class"></a>

## PluginTimeout class

Raised into a handler that ran past its budget.

Inherits <code>BaseException</code>.

### Detailed description

Derives from BaseException so <code>except&nbsp;Exception</code> cannot swallow it.

<a id="modeerror-class"></a>

## ModeError class

A game mode cannot start; the message says why.

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>.

<a id="unitgone-class"></a>

## UnitGone class

The unit died, or its id now belongs to another unit. Ask `world.unit(id)` again.

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>.

<a id="pluginunloaded-class"></a>

## PluginUnloaded class

Raised into a plugin's worker threads when the plugin unloads.

Inherits <code>BaseException</code>.

---

[Previous: Chat](API-Chat) | [Next: Game assets](API-Game-assets)
