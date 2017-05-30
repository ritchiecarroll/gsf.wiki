# LogicalThreadOperation.ExecuteAction Method 
 

Executes an action once on the current thread.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ExecuteAction(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> action
)
```

**VB**<br />
``` VB
Public Sub ExecuteAction ( 
	action As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>
)
```

**C++**<br />
``` C++
public:
void ExecuteAction(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ action
)
```

**F#**<br />
``` F#
member ExecuteAction : 
        action : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ExecuteAction(action);
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> to run on current thread.</dd></dl>

## Remarks
This method provides exception handling for the action passed into this method with a couple of guarantees. The first is that regardless of what thread is executing the action passed into this method, the exception will be raised on the thread that the logical operation runs on. The second is that the RunIfPending method will be called if an exception does occur in the given action.

## See Also


#### Reference
<a href="T_GSF_Threading_LogicalThreadOperation">LogicalThreadOperation Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />