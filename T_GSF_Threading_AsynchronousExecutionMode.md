# AsynchronousExecutionMode Enumeration
 

Indicates modes of execution for the <a href="T_GSF_Threading_MixedSynchronizedOperation">MixedSynchronizedOperation</a>.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum AsynchronousExecutionMode
```

**VB**<br />
``` VB
Public Enumeration AsynchronousExecutionMode
```

**C++**<br />
``` C++
public enum class AsynchronousExecutionMode
```

**F#**<br />
``` F#
type AsynchronousExecutionMode
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.AsynchronousExecutionMode = function();
GSF.Threading.AsynchronousExecutionMode.createEnum('GSF.Threading.AsynchronousExecutionMode', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Threading.AsynchronousExecutionMode.Short">**Short**</td><td>0</td><td>Executes asynchronous operations on the thread pool (same as <a href="T_GSF_Threading_ShortSynchronizedOperation">ShortSynchronizedOperation</a>).</td></tr><tr><td /><td target="F:GSF.Threading.AsynchronousExecutionMode.Long">**Long**</td><td>1</td><td>Executes asynchronous operations on a dedicated background thread (same as <a href="T_GSF_Threading_LongSynchronizedOperation">LongSynchronizedOperation</a>).</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />