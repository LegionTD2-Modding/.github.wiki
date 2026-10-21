# Plugin lifecycle

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;plugins</code> |

The calling plugin's own lifecycle.

## Functions

| Returns | Function | |
|---|---|---|
| <code>str</code> | <code><a href="#current"><b>current</b></a>()</code> | Id of the calling plugin. |
| <code>None</code> | <code><a href="#reload"><b>reload</b></a>()</code> | Reload the calling plugin at the next frame boundary. |

## Function documentation

<a id="current"></a>

### current

<pre><b>current</b>() -&gt; str</pre>

Id of the calling plugin.

<a id="reload"></a>

### reload

<pre><b>reload</b>() -&gt; None</pre>

Reload the calling plugin at the next frame boundary. The current handler finishes first.

---

[Previous: Player actions](API-Player-actions) | [Next: Plugin settings](API-Plugin-settings)
