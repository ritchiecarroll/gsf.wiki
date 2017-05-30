# ThreadStatus Enumeration
 

Managed Thread States

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum ThreadStatus
```

**VB**<br />
``` VB
Public Enumeration ThreadStatus
```

**C++**<br />
``` C++
public enum class ThreadStatus
```

**F#**<br />
``` F#
type ThreadStatus
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ThreadStatus = function();
GSF.Threading.ThreadStatus.createEnum('GSF.Threading.ThreadStatus', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Threading.ThreadStatus.Unstarted">**Unstarted**</td><td>0</td><td>Thread created, not started</td></tr><tr><td /><td target="F:GSF.Threading.ThreadStatus.Queued">**Queued**</td><td>1</td><td>Thread queued for execution</td></tr><tr><td /><td target="F:GSF.Threading.ThreadStatus.Started">**Started**</td><td>2</td><td>Thread start requested, execution pending</td></tr><tr><td /><td target="F:GSF.Threading.ThreadStatus.Executing">**Executing**</td><td>3</td><td>Thread executing</td></tr><tr><td /><td target="F:GSF.Threading.ThreadStatus.Completed">**Completed**</td><td>4</td><td>Thread completed</td></tr><tr><td /><td target="F:GSF.Threading.ThreadStatus.Aborted">**Aborted**</td><td>5</td><td>Thread aborted</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />