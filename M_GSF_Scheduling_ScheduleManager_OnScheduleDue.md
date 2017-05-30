# ScheduleManager.OnScheduleDue Method 
 

Raises the <a href="E_GSF_Scheduling_ScheduleManager_ScheduleDue">ScheduleDue</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Scheduling">GSF.Scheduling</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnScheduleDue(
	<a href="T_GSF_Scheduling_Schedule">Schedule</a> schedule
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnScheduleDue ( 
	schedule As <a href="T_GSF_Scheduling_Schedule">Schedule</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnScheduleDue(
	<a href="T_GSF_Scheduling_Schedule">Schedule</a>^ schedule
)
```

**F#**<br />
``` F#
abstract OnScheduleDue : 
        schedule : <a href="T_GSF_Scheduling_Schedule">Schedule</a> -> unit 
override OnScheduleDue : 
        schedule : <a href="T_GSF_Scheduling_Schedule">Schedule</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnScheduleDue(schedule);
```


#### Parameters
&nbsp;<dl><dt>schedule</dt><dd>Type: <a href="T_GSF_Scheduling_Schedule">GSF.Scheduling.Schedule</a><br /><a href="T_GSF_Scheduling_Schedule">Schedule</a> to send to <a href="E_GSF_Scheduling_ScheduleManager_ScheduleDue">ScheduleDue</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Scheduling_ScheduleManager">ScheduleManager Class</a><br /><a href="N_GSF_Scheduling">GSF.Scheduling Namespace</a><br />