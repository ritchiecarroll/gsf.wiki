# ScheduledTask.Running Event
 

Occurs every time the task should run.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Threading_ScheduledTaskRunningReason">ScheduledTaskRunningReason</a>>> Running
```

**VB**<br />
``` VB
Public Event Running As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_Threading_ScheduledTaskRunningReason">ScheduledTaskRunningReason</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Threading_ScheduledTaskRunningReason">ScheduledTaskRunningReason</a>>^>^ Running {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Threading_ScheduledTaskRunningReason">ScheduledTaskRunningReason</a>>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Threading_ScheduledTaskRunningReason">ScheduledTaskRunningReason</a>>^>^ value);
}
```

**F#**<br />
``` F#
member Running : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Threading_ScheduledTaskRunningReason">ScheduledTaskRunningReason</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Threading_ScheduledTaskRunningReason">ScheduledTaskRunningReason</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_Running(value);
function remove_Running(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_Threading_ScheduledTaskRunningReason">ScheduledTaskRunningReason</a>))

## See Also


#### Reference
<a href="T_GSF_Threading_ScheduledTask">ScheduledTask Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />