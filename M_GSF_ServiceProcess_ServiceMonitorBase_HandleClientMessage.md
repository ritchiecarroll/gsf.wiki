# ServiceMonitorBase.HandleClientMessage Method 
 

Handles messages sent by a client.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void HandleClientMessage(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] args
)
```

**VB**<br />
``` VB
Public Overridable Sub HandleClientMessage ( 
	args As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
)
```

**C++**<br />
``` C++
public:
virtual void HandleClientMessage(
	array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ args
)
```

**F#**<br />
``` F#
abstract HandleClientMessage : 
        args : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] -> unit 
override HandleClientMessage : 
        args : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] -> unit 
```

**JavaScript**<br />
``` JavaScript
function HandleClientMessage(args);
```


#### Parameters
&nbsp;<dl><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Arguments provided by the client.</dd></dl>

#### Implements
<a href="M_GSF_ServiceProcess_IServiceMonitor_HandleClientMessage">IServiceMonitor.HandleClientMessage(String[])</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceMonitorBase">ServiceMonitorBase Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />