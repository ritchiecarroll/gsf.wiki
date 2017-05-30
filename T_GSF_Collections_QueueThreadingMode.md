# QueueThreadingMode Enumeration
 

Enumeration of possible <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> threading modes.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum QueueThreadingMode
```

**VB**<br />
``` VB
Public Enumeration QueueThreadingMode
```

**C++**<br />
``` C++
public enum class QueueThreadingMode
```

**F#**<br />
``` F#
type QueueThreadingMode
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.QueueThreadingMode = function();
GSF.Collections.QueueThreadingMode.createEnum('GSF.Collections.QueueThreadingMode', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Collections.QueueThreadingMode.Asynchronous">**Asynchronous**</td><td>0</td><td>Processes several items in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> at once on different threads, where processing order is not important.</td></tr><tr><td /><td target="F:GSF.Collections.QueueThreadingMode.Synchronous">**Synchronous**</td><td>1</td><td>Processes items in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> one at a time on a single thread, where processing order is important.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />