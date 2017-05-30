# ShutdownHandlerOrder Enumeration
 

The order in which the specified callback should occur when shutting down.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum ShutdownHandlerOrder
```

**VB**<br />
``` VB
Public Enumeration ShutdownHandlerOrder
```

**C++**<br />
``` C++
public enum class ShutdownHandlerOrder
```

**F#**<br />
``` F#
type ShutdownHandlerOrder
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ShutdownHandlerOrder = function();
GSF.Threading.ShutdownHandlerOrder.createEnum('GSF.Threading.ShutdownHandlerOrder', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Threading.ShutdownHandlerOrder.First">**First**</td><td>0</td><td>This queue is processed first. Unless there is a compelling reason to execute first, select the Default one.</td></tr><tr><td /><td target="F:GSF.Threading.ShutdownHandlerOrder.Default">**Default**</td><td>1</td><td>This shutdown order occurs after First, but before Last.</td></tr><tr><td /><td target="F:GSF.Threading.ShutdownHandlerOrder.Last">**Last**</td><td>2</td><td>This queue is processed last. Items such as flushing application logs should go here.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />