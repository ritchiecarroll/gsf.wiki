# ScheduledTaskRunningReason Enumeration
 

Metadata about why this worker was called.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum ScheduledTaskRunningReason
```

**VB**<br />
``` VB
Public Enumeration ScheduledTaskRunningReason
```

**C++**<br />
``` C++
public enum class ScheduledTaskRunningReason
```

**F#**<br />
``` F#
type ScheduledTaskRunningReason
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ScheduledTaskRunningReason = function();
GSF.Threading.ScheduledTaskRunningReason.createEnum('GSF.Threading.ScheduledTaskRunningReason', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Threading.ScheduledTaskRunningReason.Running">**Running**</td><td>0</td><td>A normal run was scheduled.</td></tr><tr><td /><td target="F:GSF.Threading.ScheduledTaskRunningReason.Disposing">**Disposing**</td><td>1</td><td>Dispose was called and execution will terminate after this function call.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />