# ThreadingMode Enumeration
 

Specifies the threading mode to use for the <a href="T_GSF_Threading_ScheduledTask">ScheduledTask</a>

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum ThreadingMode
```

**VB**<br />
``` VB
Public Enumeration ThreadingMode
```

**C++**<br />
``` C++
public enum class ThreadingMode
```

**F#**<br />
``` F#
type ThreadingMode
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ThreadingMode = function();
GSF.Threading.ThreadingMode.createEnum('GSF.Threading.ThreadingMode', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Threading.ThreadingMode.DedicatedForeground">**DedicatedForeground**</td><td>0</td><td>A dedicated thread that is a foreground thread.</td></tr><tr><td /><td target="F:GSF.Threading.ThreadingMode.DedicatedBackground">**DedicatedBackground**</td><td>1</td><td>A dedicated thread that is a background thread.</td></tr><tr><td /><td target="F:GSF.Threading.ThreadingMode.ThreadPool">**ThreadPool**</td><td>2</td><td>A background thread from the thread pool.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />