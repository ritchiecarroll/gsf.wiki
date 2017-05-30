# ServiceProcessState Enumeration
 

Indicates the current state of <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum ServiceProcessState
```

**VB**<br />
``` VB
Public Enumeration ServiceProcessState
```

**C++**<br />
``` C++
public enum class ServiceProcessState
```

**F#**<br />
``` F#
type ServiceProcessState
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceProcess.ServiceProcessState = function();
GSF.ServiceProcess.ServiceProcessState.createEnum('GSF.ServiceProcess.ServiceProcessState', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.ServiceProcess.ServiceProcessState.Unprocessed">**Unprocessed**</td><td>0</td><td><a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> has not been started.</td></tr><tr><td /><td target="F:GSF.ServiceProcess.ServiceProcessState.Processing">**Processing**</td><td>1</td><td><a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> is currently executing.</td></tr><tr><td /><td target="F:GSF.ServiceProcess.ServiceProcessState.Processed">**Processed**</td><td>2</td><td><a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> has completed processing.</td></tr><tr><td /><td target="F:GSF.ServiceProcess.ServiceProcessState.Aborted">**Aborted**</td><td>3</td><td><a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> was aborted.</td></tr><tr><td /><td target="F:GSF.ServiceProcess.ServiceProcessState.Exception">**Exception**</td><td>4</td><td><a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a> stopped due to exception.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />