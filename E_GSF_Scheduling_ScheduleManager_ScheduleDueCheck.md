# ScheduleManager.ScheduleDueCheck Event
 

Occurs when the a particular <a href="T_GSF_Scheduling_Schedule">Schedule</a> is being checked to see if it is due.

**Namespace:**&nbsp;<a href="N_GSF_Scheduling">GSF.Scheduling</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>>> ScheduleDueCheck
```

**VB**<br />
``` VB
Public Event ScheduleDueCheck As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_Scheduling_Schedule">Schedule</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>^>^>^ ScheduleDueCheck {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member ScheduleDueCheck : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_ScheduleDueCheck(value);
function remove_ScheduleDueCheck(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_Scheduling_Schedule">Schedule</a>))

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is the <a href="T_GSF_Scheduling_Schedule">Schedule</a> that is being checked to see if it is due.

## See Also


#### Reference
<a href="T_GSF_Scheduling_ScheduleManager">ScheduleManager Class</a><br /><a href="N_GSF_Scheduling">GSF.Scheduling Namespace</a><br />