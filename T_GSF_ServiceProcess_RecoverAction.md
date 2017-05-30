# RecoverAction Enumeration
 

Defines the recover action to be performed upon service failure.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum RecoverAction
```

**VB**<br />
``` VB
Public Enumeration RecoverAction
```

**C++**<br />
``` C++
public enum class RecoverAction
```

**F#**<br />
``` F#
type RecoverAction
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceProcess.RecoverAction = function();
GSF.ServiceProcess.RecoverAction.createEnum('GSF.ServiceProcess.RecoverAction', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.ServiceProcess.RecoverAction.None">**None**</td><td>0</td><td>No action.</td></tr><tr><td /><td target="F:GSF.ServiceProcess.RecoverAction.Restart">**Restart**</td><td>1</td><td>Restart the service.</td></tr><tr><td /><td target="F:GSF.ServiceProcess.RecoverAction.Reboot">**Reboot**</td><td>2</td><td>Reboot the computer.</td></tr><tr><td /><td target="F:GSF.ServiceProcess.RecoverAction.RunCommand">**RunCommand**</td><td>3</td><td>Run a command.</td></tr></table>

## Remarks
Enum values correspond to Win32 equivalents.

## See Also


#### Reference
<a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />