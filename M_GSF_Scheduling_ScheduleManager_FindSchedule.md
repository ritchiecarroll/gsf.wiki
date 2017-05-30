# ScheduleManager.FindSchedule Method 
 

Searches for the <a href="T_GSF_Scheduling_Schedule">Schedule</a> with the specified name.

**Namespace:**&nbsp;<a href="N_GSF_Scheduling">GSF.Scheduling</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Scheduling_Schedule">Schedule</a> FindSchedule(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> scheduleName
)
```

**VB**<br />
``` VB
Public Function FindSchedule ( 
	scheduleName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Scheduling_Schedule">Schedule</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Scheduling_Schedule">Schedule</a>^ FindSchedule(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ scheduleName
)
```

**F#**<br />
``` F#
member FindSchedule : 
        scheduleName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Scheduling_Schedule">Schedule</a> 

```

**JavaScript**<br />
``` JavaScript
function FindSchedule(scheduleName);
```


#### Parameters
&nbsp;<dl><dt>scheduleName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the <a href="T_GSF_Scheduling_Schedule">Schedule</a> to be obtained.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Scheduling_Schedule">Schedule</a><br /><a href="T_GSF_Scheduling_Schedule">Schedule</a> object if a match is found; otherwise null.

## See Also


#### Reference
<a href="T_GSF_Scheduling_ScheduleManager">ScheduleManager Class</a><br /><a href="N_GSF_Scheduling">GSF.Scheduling Namespace</a><br />