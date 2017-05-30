# ServiceInstallerEx.ExecuteActionsOnNonCrashErrors Property 
 

Sets flag that determines when failure actions are to be executed.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ExecuteActionsOnNonCrashErrors { set; }
```

**VB**<br />
``` VB
Public WriteOnly Property ExecuteActionsOnNonCrashErrors As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ExecuteActionsOnNonCrashErrors {
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member ExecuteActionsOnNonCrashErrors : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with set

```

**JavaScript**<br />
``` JavaScript
function set_ExecuteActionsOnNonCrashErrors(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks

If this member is `true` and the service has configured failure actions, the failure actions are queued if the service process terminates without reporting a status of SERVICE_STOPPED or if it enters the SERVICE_STOPPED state but the exit code returned in the SERVICE_STATUS structure is not ERROR_SUCCESS (0).

If this member is `false` and the service has configured failure actions, the failure actions are queued only if the service terminates without reporting a status of SERVICE_STOPPED.

This setting is ignored unless the service has configured failure actions.


## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceInstallerEx">ServiceInstallerEx Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />