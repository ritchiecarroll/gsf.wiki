# ScheduleManager.OnScheduleDueCheck Method 
 

Raises the <a href="E_GSF_Scheduling_ScheduleManager_ScheduleDueCheck">ScheduleDueCheck</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Scheduling">GSF.Scheduling</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnScheduleDueCheck(
	<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>> e
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnScheduleDueCheck ( 
	e As <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_Scheduling_Schedule">Schedule</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void OnScheduleDueCheck(
	<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>^>^ e
)
```

**F#**<br />
``` F#
abstract OnScheduleDueCheck : 
        e : <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>> -> unit 
override OnScheduleDueCheck : 
        e : <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnScheduleDueCheck(e);
```


#### Parameters
&nbsp;<dl><dt>e</dt><dd>Type: <a href="T_GSF_EventArgs_1">GSF.EventArgs</a>(<a href="T_GSF_Scheduling_Schedule">Schedule</a>)<br />Event data.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Scheduling_ScheduleManager">ScheduleManager Class</a><br /><a href="N_GSF_Scheduling">GSF.Scheduling Namespace</a><br />