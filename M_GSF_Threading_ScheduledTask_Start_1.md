# ScheduledTask.Start Method (Int32)
 

Starts a timer to run the task after a provided interval.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Start(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> delay
)
```

**VB**<br />
``` VB
Public Sub Start ( 
	delay As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void Start(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> delay
)
```

**F#**<br />
``` F#
member Start : 
        delay : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Start(delay);
```


#### Parameters
&nbsp;<dl><dt>delay</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the delay in milliseconds before the task should run</dd></dl>

## Remarks

If a timer is currently pending, this function will do nothing. Do not use this function to reset or restart an existing timer.

If called while working, a subsequent timer will be scheduled, but delay will not start until after the worker has completed.

This method is safe to call from any thread, including the worker thread. If disposed, this method will no nothing.


## See Also


#### Reference
<a href="T_GSF_Threading_ScheduledTask">ScheduledTask Class</a><br /><a href="Overload_GSF_Threading_ScheduledTask_Start">Start Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />