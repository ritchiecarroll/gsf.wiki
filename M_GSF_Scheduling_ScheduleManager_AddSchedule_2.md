# ScheduleManager.AddSchedule Method (String, String, String)
 

Attempts to add a new <a href="T_GSF_Scheduling_Schedule">Schedule</a>.

**Namespace:**&nbsp;<a href="N_GSF_Scheduling">GSF.Scheduling</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AddSchedule(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> scheduleName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> scheduleRule,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> scheduleDescription
)
```

**VB**<br />
``` VB
Public Function AddSchedule ( 
	scheduleName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	scheduleRule As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	scheduleDescription As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AddSchedule(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ scheduleName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ scheduleRule, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ scheduleDescription
)
```

**F#**<br />
``` F#
member AddSchedule : 
        scheduleName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        scheduleRule : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        scheduleDescription : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function AddSchedule(scheduleName, scheduleRule, scheduleDescription);
```


#### Parameters
&nbsp;<dl><dt>scheduleName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the new <a href="T_GSF_Scheduling_Schedule">Schedule</a>.</dd><dt>scheduleRule</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Rule of the new <a href="T_GSF_Scheduling_Schedule">Schedule</a>.</dd><dt>scheduleDescription</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Description of the new <a href="T_GSF_Scheduling_Schedule">Schedule</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if a new <a href="T_GSF_Scheduling_Schedule">Schedule</a> was added; otherwise false.

## See Also


#### Reference
<a href="T_GSF_Scheduling_ScheduleManager">ScheduleManager Class</a><br /><a href="Overload_GSF_Scheduling_ScheduleManager_AddSchedule">AddSchedule Overload</a><br /><a href="N_GSF_Scheduling">GSF.Scheduling Namespace</a><br />