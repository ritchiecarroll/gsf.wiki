# Schedule Constructor (String)
 

Initializes a new instance of the <a href="T_GSF_Scheduling_Schedule">Schedule</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Scheduling">GSF.Scheduling</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Schedule(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name
)
```

**VB**<br />
``` VB
Public Sub New ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
Schedule(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name
)
```

**F#**<br />
``` F#
new : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> Schedule
```

**JavaScript**<br />
``` JavaScript
GSF.Scheduling.Schedule = function(name);
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the schedule.</dd></dl>

## Remarks
Default <a href="P_GSF_Scheduling_Schedule_Rule">Rule</a> of '* * * * *' is used.

## See Also


#### Reference
<a href="T_GSF_Scheduling_Schedule">Schedule Class</a><br /><a href="Overload_GSF_Scheduling_Schedule__ctor">Schedule Overload</a><br /><a href="N_GSF_Scheduling">GSF.Scheduling Namespace</a><br />