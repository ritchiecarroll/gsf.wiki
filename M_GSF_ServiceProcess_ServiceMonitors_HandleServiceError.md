# ServiceMonitors.HandleServiceError Method 
 

Handles messages received by the service whenever the service encounters an error.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void HandleServiceError(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> ex
)
```

**VB**<br />
``` VB
Public Sub HandleServiceError ( 
	ex As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
public:
void HandleServiceError(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ ex
)
```

**F#**<br />
``` F#
member HandleServiceError : 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function HandleServiceError(ex);
```


#### Parameters
&nbsp;<dl><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The exception received from the service.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceMonitors">ServiceMonitors Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />