# ScheduledTask.Dispose Method 
 

Starts the disposing process of exiting the worker thread.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Dispose()
```

**VB**<br />
``` VB
Public Sub Dispose
```

**C++**<br />
``` C++
public:
virtual void Dispose() sealed
```

**F#**<br />
``` F#
abstract Dispose : unit -> unit 
override Dispose : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Dispose();
```


#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">IDisposable.Dispose()</a><br />

## Remarks

Callback will be invoked one more time. Duplicate calls are ignored.

Unless called from the worker thread, this method will block until the dispose has successfully completed.


## See Also


#### Reference
<a href="T_GSF_Threading_ScheduledTask">ScheduledTask Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />