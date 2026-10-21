# Raw game access

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;advanced</code> |

Raw access to the game, for what the event API does not cover.

## Classes

| Class | |
|---|---|
| <code><a href="#patch-class"><b>Patch</b></a></code> | A Harmony patch owned by the plugin. |

## Functions

| Returns | Function | |
|---|---|---|
| <code><a href="#patch-class">Patch</a></code> | <code><a href="#patch"><b>patch</b></a>(target: str, pre: Callable &#124; None = None, post: Callable &#124; None = None)</code> | Patch `"Namespace.Type:Method"` with a Python prefix and/or postfix. |
| <code>object</code> | <code><a href="#type"><b>type</b></a>(name: str)</code> | The .NET class `name` (for example `"Assets.Api.UnitApi"`), to call game APIs directly. |

## Detailed description

`patch` needs the `actions` capability, so it works on local servers only, and refuses the
types of ProLeak and its mod loader. `type` hands out raw game classes and also works on local
servers only.
Names follow the game and change between game versions.

## Function documentation

<a id="patch"></a>

### patch

<pre><b>patch</b>(target: str, pre: Callable | None = None, post: Callable | None = None) -&gt; <a href="#patch-class">Patch</a></pre>

Patch `"Namespace.Type:Method"` with a Python prefix and/or postfix.

<code>pre(instance,&nbsp;args)</code> may return False to skip the original; `post(instance, args,
result)` sees the return value.

<a id="type"></a>

### type

<pre><b>type</b>(name: str) -&gt; object</pre>

The .NET class `name` (for example `"Assets.Api.UnitApi"`), to call game APIs directly.

Local servers only; raises `NotAllowedHere` elsewhere.

<a id="patch-class"></a>

## Patch class

A Harmony patch owned by the plugin. Removed on unload or with [remove](API-Raw-game-access#patch-remove).

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#patch-remove"><b>remove</b></a>()</code> | Remove the patch now. |

### Method documentation

<a id="patch-remove"></a>

#### remove

<pre><b>remove</b>() -&gt; None</pre>

Remove the patch now.

---

[Previous: Plugin settings](API-Plugin-settings) | [Next: Server kinds](API-Server-kinds)
