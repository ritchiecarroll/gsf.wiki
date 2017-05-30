# ScheduleManager.Schedules Property 
 

Gets a list of all <a href="T_GSF_Scheduling_Schedule">Schedule</a> monitored by the <a href="T_GSF_Scheduling_ScheduleManager">ScheduleManager</a> object.

**Namespace:**&nbsp;<a href="N_GSF_Scheduling">GSF.Scheduling</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Content)]
public <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>> Schedules { get; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Content)>
Public ReadOnly Property Schedules As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="T_GSF_Scheduling_Schedule">Schedule</a>)
	Get
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>::Content)]
property <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>^>^ Schedules {
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>^>^ get ();
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Content)>]
member Schedules : <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_Scheduling_Schedule">Schedule</a>> with get

```

**JavaScript**<br />
``` JavaScript
function get_Schedules();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(<a href="T_GSF_Scheduling_Schedule">Schedule</a>)

## Remarks
Thread-safety Warning: Due to the asynchronous nature of <a href="T_GSF_Scheduling_ScheduleManager">ScheduleManager</a>, a lock must be obtained on Schedules before accessing it.

## See Also


#### Reference
<a href="T_GSF_Scheduling_ScheduleManager">ScheduleManager Class</a><br /><a href="N_GSF_Scheduling">GSF.Scheduling Namespace</a><br />