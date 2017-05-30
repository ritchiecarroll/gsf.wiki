# ScheduledTask.Start Method 
 

Starts the task immediately, or if one was scheduled, starts the scheduled task immediately

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Start()
```

**VB**<br />
``` VB
Public Sub Start
```

**C++**<br />
``` C++
public:
void Start()
```

**F#**<br />
``` F#
member Start : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function Start();
```


## Remarks

If this is called after a <a href="M_GSF_Threading_ScheduledTask_Start_1">Start(Int32)</a> the timer will be canceled and the process will still start immediately.

This method is safe to call from any thread, including the worker thread. If disposed, this method will no nothing.


## See Also


#### Reference
<a href="T_GSF_Threading_ScheduledTask">ScheduledTask Class</a><br /><a href="Overload_GSF_Threading_ScheduledTask_Start">Start Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />