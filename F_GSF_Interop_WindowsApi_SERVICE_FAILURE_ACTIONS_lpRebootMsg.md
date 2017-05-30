# WindowsApi.SERVICE_FAILURE_ACTIONS.lpRebootMsg Field
 

The message to be broadcast to server users before rebooting in response to the SC_ACTION_REBOOT service controller action.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> lpRebootMsg
```

**VB**<br />
``` VB
Public lpRebootMsg As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ lpRebootMsg
```

**F#**<br />
``` F#
val mutable lpRebootMsg: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>
```

**JavaScript**<br />
``` JavaScript
var lpRebootMsg
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks
If this value is NULL, the reboot message is unchanged. If the value is an empty string (""), the reboot message is deleted and no message is broadcast.

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS">WindowsApi.SERVICE_FAILURE_ACTIONS Structure</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />