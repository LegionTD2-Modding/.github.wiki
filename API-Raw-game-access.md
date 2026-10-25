# Raw game access

```python
from proleak import advanced
```

Raw access to the game, for what the event API does not cover.

## Classes

| Class | Description |
|---|---|
| <code><a href="#patch-class"><b>Patch</b></a></code> | A Harmony patch owned by the plugin. |

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#patch"><b>patch</b></a>(target: str, pre: Callable &#124; None = None, post: Callable &#124; None = None)</code> | <code><a href="#patch-class">Patch</a></code> | Patch `"Namespace.Type:Method"` with a Python prefix and/or postfix. |
| <code><a href="#type"><b>type</b></a>(name: str)</code> | <code>object</code> | The .NET class `name` (for example `"Assets.Api.UnitApi"`), to call game APIs directly. |

## Detailed description

`patch` needs the `actions` capability, so it works on local servers only, and refuses the
types of ProLeak and its mod loader. `type` hands out raw game classes and also works on local
servers only.
Names follow the game and change between game versions.

## Function documentation

<a id="patch"></a>

<div class="api-signature" markdown="1">

```python
# Patch "Namespace.Type:Method" with a Python prefix and/or postfix.
def patch(
    target: str,
    pre: Callable | None = None,
    post: Callable | None = None,
) -> Patch
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

<code>pre(instance,&nbsp;args)</code> may return False to skip the original; `post(instance, args,
result)` sees the return value.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>target</code> | <code>str</code> | required | The game method, as `"Namespace.Type:Method"`. |
| <code>pre</code> | <code>Callable &#124; None</code> | <code>None</code> | Runs before the method as <code>pre(instance,&nbsp;args)</code>; returning False skips the method. None: no prefix. |
| <code>post</code> | <code>Callable &#124; None</code> | <code>None</code> | Runs after the method as <code>post(instance,&nbsp;args,&nbsp;result)</code>. None: no postfix. |

</details>

<a id="type"></a>

<div class="api-signature" markdown="1">

```python
# The .NET class name (for example "Assets.Api.UnitApi"), to call game APIs
# directly.
def type(name: str) -> object
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

Local servers only; raises `NotAllowedHere` elsewhere.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The class's full .NET name, such as `"Assets.Api.UnitApi"`. |

</details>

<a id="patch-class"></a>

<div class="api-signature" markdown="1">

```python
# A Harmony patch owned by the plugin. Removed on unload or with remove.
class Patch
```

</div>

| Method | Returns | Description |
|---|---|---|
| <code><a href="#patch-remove"><b>remove</b></a>()</code> | <code>None</code> | Remove the patch now. |

### Method documentation

<a id="patch-remove"></a>

<div class="api-signature" markdown="1">

```python
# Remove the patch now.
def remove() -> None
```

</div>

---

[Previous: Plugin settings](API-Plugin-settings) | [Next: Server kinds](API-Server-kinds)
