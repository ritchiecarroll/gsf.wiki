# LogicalThreadOperation.RequeueAction Method 
 

If the operation is running, the action has yet to be executed, and the given priority level differs from the queued action's priority level, this method will requeue the action at the given priority level.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void RequeueAction(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> priority
)
```

**VB**<br />
``` VB
Public Sub RequeueAction ( 
	priority As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void RequeueAction(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> priority
)
```

**F#**<br />
``` F#
member RequeueAction : 
        priority : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function RequeueAction(priority);
```


#### Parameters
&nbsp;<dl><dt>priority</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The priority at which the current operation should be requeued.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_LogicalThreadOperation">LogicalThreadOperation Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />