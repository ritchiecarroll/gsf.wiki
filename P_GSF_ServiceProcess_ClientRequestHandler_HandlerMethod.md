# ClientRequestHandler.HandlerMethod Property 
 

Gets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> method that gets invoked for processing the <a href="P_GSF_ServiceProcess_ClientRequestHandler_Command">Command</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>> HandlerMethod { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property HandlerMethod As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>)
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>^>^ HandlerMethod {
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>^>^ get ();
}
```

**F#**<br />
``` F#
member HandlerMethod : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>> with get

```

**JavaScript**<br />
``` JavaScript
function get_HandlerMethod();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>)

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />