# SynchronizedOperationBase.RunOnce Method 
 

Executes the action on this thread or marks the operation as pending if the operation is already running.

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
virtual void RunOnce() sealed
```

**F#**<br />
``` F#
abstract RunOnce : unit -> unit 
override RunOnce : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function RunOnce();
```


#### Implements
<a href="M_GSF_Threading_ISynchronizedOperation_RunOnce">ISynchronizedOperation.RunOnce()</a><br />

## Remarks
When the operation is marked as pending, it will run again after the operation that is currently running has completed. This is useful if an update has invalidated the operation that is currently running and will therefore need to be run again.

## See Also


#### Reference
<a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />