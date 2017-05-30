# LogicalThreadOperation.RunOnce Method 
 

Executes the action on the current thread or marks the operation as pending if the operation is already running.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void RunOnce()
```

**VB**<br />
``` VB
Public Sub RunOnce
```

**C++**<br />
``` C++
public:
void RunOnce()
```

**F#**<br />
``` F#
member RunOnce : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function RunOnce();
```


## Remarks
When the operation is marked as pending, it will run again at the next call to <a href="M_GSF_Threading_LogicalThreadOperation_RunIfPending">RunIfPending()</a>. This can be useful if an update to an object's state has invalidated the operation that is currently running and will therefore need to be run again.

## See Also


#### Reference
<a href="T_GSF_Threading_LogicalThreadOperation">LogicalThreadOperation Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />