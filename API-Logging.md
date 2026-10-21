# Logging

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;log</code> |

Unified logging. <code>from&nbsp;proleak&nbsp;import&nbsp;log</code> then `log.info("...")`.

## Classes

| Class | |
|---|---|
| <code><a href="#logger-class"><b>Logger</b></a></code> | A logger bound to one plugin id (`ctx.log` in `on_load`). |

## Functions

| Returns | Function | |
|---|---|---|
| <code>None</code> | <code><a href="#debug"><b>debug</b></a>(message: object)</code> | Log at debug level as the calling plugin. |
| <code>None</code> | <code><a href="#info"><b>info</b></a>(message: object)</code> | Log at info level as the calling plugin. |
| <code>None</code> | <code><a href="#warning"><b>warning</b></a>(message: object)</code> | Log at warning level as the calling plugin. |
| <code>None</code> | <code><a href="#error"><b>error</b></a>(message: object)</code> | Log at error level as the calling plugin. |
| <code>None</code> | <code><a href="#route_stdio"><b>route_stdio</b></a>()</code> | Send print() and the logging module to ProLeak's log. |

## Detailed description

Lines go to the BepInEx console, `ProLeak/logs/<plugin>.log`, the Mods menu log tab and
the event stream. `print` and the `logging` module end up in the same place.

## Function documentation

<a id="debug"></a>

### debug

<pre><b>debug</b>(message: object) -&gt; None</pre>

Log at debug level as the calling plugin.

<a id="info"></a>

### info

<pre><b>info</b>(message: object) -&gt; None</pre>

Log at info level as the calling plugin.

<a id="warning"></a>

### warning

<pre><b>warning</b>(message: object) -&gt; None</pre>

Log at warning level as the calling plugin.

<a id="error"></a>

### error

<pre><b>error</b>(message: object) -&gt; None</pre>

Log at error level as the calling plugin.

<a id="route_stdio"></a>

### route_stdio

<pre><b>route_stdio</b>() -&gt; None</pre>

Send print() and the logging module to ProLeak's log.

<a id="logger-class"></a>

## Logger class

A logger bound to one plugin id (`ctx.log` in `on_load`).

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#logger-debug"><b>debug</b></a>(message: object)</code> | Log at debug level as this logger's plugin. |
| <code>None</code> | <code><a href="#logger-info"><b>info</b></a>(message: object)</code> | Log at info level as this logger's plugin. |
| <code>None</code> | <code><a href="#logger-warning"><b>warning</b></a>(message: object)</code> | Log at warning level as this logger's plugin. |
| <code>None</code> | <code><a href="#logger-error"><b>error</b></a>(message: object)</code> | Log at error level as this logger's plugin. |

### Method documentation

<a id="logger-debug"></a>

#### debug

<pre><b>debug</b>(message: object) -&gt; None</pre>

Log at debug level as this logger's plugin.

<a id="logger-info"></a>

#### info

<pre><b>info</b>(message: object) -&gt; None</pre>

Log at info level as this logger's plugin.

<a id="logger-warning"></a>

#### warning

<pre><b>warning</b>(message: object) -&gt; None</pre>

Log at warning level as this logger's plugin.

<a id="logger-error"></a>

#### error

<pre><b>error</b>(message: object) -&gt; None</pre>

Log at error level as this logger's plugin.

---

[Previous: Game state](API-Game-state) | [Next: Mouse and keyboard](API-Mouse-and-keyboard)
