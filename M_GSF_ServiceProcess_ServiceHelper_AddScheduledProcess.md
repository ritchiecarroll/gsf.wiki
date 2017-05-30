# ServiceHelper.AddScheduledProcess Method (Action(String, Object[]), String, Object[], String)
 

Adds a new <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> to the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a> that executes on a schedule.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AddScheduledProcess(
	<a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[]> processExecutionMethod,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> processName,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] processArguments,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> processSchedule
)
```

**VB**<br />
``` VB
Public Function AddScheduledProcess ( 
	processExecutionMethod As <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()),
	processName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	processArguments As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>(),
	processSchedule As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AddScheduledProcess(
	<a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^>^ processExecutionMethod, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ processName, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ processArguments, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ processSchedule
)
```

**F#**<br />
``` F#
member AddScheduledProcess : 
        processExecutionMethod : <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[]> * 
        processName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        processArguments : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] * 
        processSchedule : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function AddScheduledProcess(processExecutionMethod, processName, processArguments, processSchedule);
```


#### Parameters
&nbsp;<dl><dt>processExecutionMethod</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[])<br />The <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> to be invoked the <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> is started.</dd><dt>processName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> being added.</dd><dt>processArguments</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />Arguments to be passed in to the *processExecutionMethod* during execution.</dd><dt>processSchedule</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /><a href="T_GSF_Scheduling_Schedule">Schedule</a> for the execution of the <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> does not exist already and is added and scheduled, otherwise false.

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="Overload_GSF_ServiceProcess_ServiceHelper_AddScheduledProcess">AddScheduledProcess Overload</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />