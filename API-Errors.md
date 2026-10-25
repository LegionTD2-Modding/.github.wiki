# Errors

```python
from proleak import errors
```

Exceptions raised by the ProLeak API.

[Exceptions](#exceptions) | [Functions](#functions)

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

<a id="proleakerror-class"></a>

<div class="api-signature" markdown="1">

```python
# Base class of ProLeak API errors.
class ProLeakError(Exception)
```

</div>

Inherits <code>Exception</code>.

<a id="readonlyfield-class"></a>

<div class="api-signature" markdown="1">

```python
# The field cannot be written (not editable, or a post handler).
class ReadOnlyField(ProLeakError, AttributeError)
```

</div>

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>AttributeError</code>.

<a id="notcancellable-class"></a>

<div class="api-signature" markdown="1">

```python
# The event cannot be cancelled (not cancellable, or a post handler).
class NotCancellable(ProLeakError)
```

</div>

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>.

<a id="fieldtypeerror-class"></a>

<div class="api-signature" markdown="1">

```python
# The value has the wrong type or range for the field.
class FieldTypeError(ProLeakError, TypeError)
```

</div>

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>TypeError</code>.

<a id="eventexpired-class"></a>

<div class="api-signature" markdown="1">

```python
# The event was used after its dispatch ended. Keep values, not events.
class EventExpired(ProLeakError)
```

</div>

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>.

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import on

dead = []

@on("unit.died")
def died(ev):
    dead.append(ev.unit)                # keep the value: ev itself expires with the handler
```

</details>

<a id="notallowedhere-class"></a>

<div class="api-signature" markdown="1">

```python
# The current server kind does not allow this capability.
class NotAllowedHere(ProLeakError, PermissionError)
```

</div>

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>PermissionError</code>.

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import chat, errors

try:
    chat.send("gl hf")
except errors.NotAllowedHere:
    chat.say("sending needs a local game")
```

</details>

<a id="unknownevent-class"></a>

<div class="api-signature" markdown="1">

```python
# No event has this name.
class UnknownEvent(ProLeakError, LookupError)
```

</div>

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>LookupError</code>.

<a id="eventunavailable-class"></a>

<div class="api-signature" markdown="1">

```python
# The event exists but its game hook did not resolve on this game version.
class EventUnavailable(ProLeakError)
```

</div>

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>.

<a id="featureunavailable-class"></a>

<div class="api-signature" markdown="1">

```python
# A ProLeak feature is off on this game version: what it uses changed in the
# game.
class FeatureUnavailable(ProLeakError)
```

</div>

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>.

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

The player can run it anyway from <code>Mods&nbsp;&gt;&nbsp;Advanced&nbsp;&gt;&nbsp;Game&nbsp;version</code>.

</details>

<a id="actionunavailable-class"></a>

<div class="api-signature" markdown="1">

```python
# The player action's game calls changed on this game version.
class ActionUnavailable(FeatureUnavailable)
```

</div>

Inherits <code><a href="#featureunavailable-class">FeatureUnavailable</a></code>.

<a id="advancedunavailable-class"></a>

<div class="api-signature" markdown="1">

```python
# The game type an advanced call names changed on this game version.
class AdvancedUnavailable(FeatureUnavailable)
```

</div>

Inherits <code><a href="#featureunavailable-class">FeatureUnavailable</a></code>.

<a id="postonlyevent-class"></a>

<div class="api-signature" markdown="1">

```python
# The event is raised after the game acts only; it has no pre=True phase.
class PostOnlyEvent(ProLeakError, ValueError)
```

</div>

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>ValueError</code>.

<a id="wrongthread-class"></a>

<div class="api-signature" markdown="1">

```python
# This API must be called from the game's main thread.
class WrongThread(ProLeakError, RuntimeError)
```

</div>

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>RuntimeError</code>.

<a id="blockingcallonmainthread-class"></a>

<div class="api-signature" markdown="1">

```python
# A blocking call was made from a main-thread handler. Use proleak.tasks.
class BlockingCallOnMainThread(ProLeakError, RuntimeError)
```

</div>

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>, <code>RuntimeError</code>.

<a id="plugintimeout-class"></a>

<div class="api-signature" markdown="1">

```python
# Raised into a handler that ran past its budget.
class PluginTimeout(BaseException)
```

</div>

Inherits <code>BaseException</code>.

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

Derives from BaseException so <code>except&nbsp;Exception</code> cannot swallow it.

</details>

<a id="modeerror-class"></a>

<div class="api-signature" markdown="1">

```python
# A game mode cannot start; the message says why.
class ModeError(ProLeakError)
```

</div>

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>.

<a id="unitgone-class"></a>

<div class="api-signature" markdown="1">

```python
# The unit died, or its id now belongs to another unit. Ask world.unit(id)
# again.
class UnitGone(ProLeakError)
```

</div>

Inherits <code><a href="#proleakerror-class">ProLeakError</a></code>.

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import errors

def health(unit):
    try:
        return unit.hp
    except errors.UnitGone:
        return 0.0
```

</details>

<a id="pluginunloaded-class"></a>

<div class="api-signature" markdown="1">

```python
# Raised into a plugin's worker threads when the plugin unloads.
class PluginUnloaded(BaseException)
```

</div>

Inherits <code>BaseException</code>.

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import errors, tasks

def count_lines(path):
    with open(path) as big:
        try:
            total = sum(1 for _ in big)
        except errors.PluginUnloaded:
            return                      # the file closes on the way out
    tasks.call_soon_main(print, f"{total} lines")

tasks.run_in_thread(count_lines, "history.log")
```

</details>

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#mapped"><b>mapped</b></a>()</code> | <code>Iterator[None]</code> | A `with` block in which an exception from the game's .NET side becomes the matching ProLeak one. |

<a id="mapped"></a>

<div class="api-signature" markdown="1">

```python
# A with block in which an exception from the game's .NET side becomes the
# matching ProLeak one.
def mapped() -> Iterator[None]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

Wrap direct calls into game classes from [type](API-Raw-game-access#type) in it.

```python
from proleak import advanced, errors, log

SfxApi = advanced.type("Assets.Api.SfxApi")
try:
    with errors.mapped():
        SfxApi.PlayUISound("goodjob")
except errors.ProLeakError as e:
    log.warning(e)
```

</details>

---

[Previous: Chat](API-Chat) | [Next: Game assets](API-Game-assets)
