# SynchronizedOperationBase.TryRun Method 
 

Attempts to execute the action on this thread. Does nothing if the operation is already running.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void TryRun()
```

**VB**<br />
``` VB
Public Sub TryRun
```

**C++**<br />
``` C++
public:
virtual void TryRun() sealed
```

**F#**<br />
``` F#
abstract TryRun : unit -> unit 
override TryRun : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function TryRun();
```


#### Implements
<a href="M_GSF_Threading_ISynchronizedOperation_TryRun">ISynchronizedOperation.TryRun()</a><br />

## Remarks
This method does not guarantee that control will be returned to the thread that called it. If other threads continuously mark the operation as pending, this thread will continue to run the operation indefinitely.

## See Also


#### Reference
<a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />