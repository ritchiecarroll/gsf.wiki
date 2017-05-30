# WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG.bFailureAction Field
 

If this member is TRUE and the service has configured failure actions, the failure actions are queued if the service process terminates without reporting a status of SERVICE_STOPPED or if it enters the SERVICE_STOPPED state but the dwWin32ExitCode member of the SERVICE_STATUS structure is not ERROR_SUCCESS (0). If this member is FALSE and the service has configured failure actions, the failure actions are queued only if the service terminates without reporting a status of SERVICE_STOPPED.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> bFailureAction
```

**VB**<br />
``` VB
Public bFailureAction As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> bFailureAction
```

**F#**<br />
``` F#
val mutable bFailureAction: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>
```

**JavaScript**<br />
``` JavaScript
var bFailureAction
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_FLAG">WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG Structure</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />