# WindowsApi.SERVICE_FAILURE_ACTIONS.lpCommand Field
 

The command line of the process for the CreateProcess function to execute in response to the SC_ACTION_RUN_COMMAND service controller action. This process runs under the same account as the service.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> lpCommand
```

**VB**<br />
``` VB
Public lpCommand As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ lpCommand
```

**F#**<br />
``` F#
val mutable lpCommand: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>
```

**JavaScript**<br />
``` JavaScript
var lpCommand
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks
If this value is NULL, the command is unchanged. If the value is an empty string (""), the command is deleted and no program is run when the service fails.

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS">WindowsApi.SERVICE_FAILURE_ACTIONS Structure</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />