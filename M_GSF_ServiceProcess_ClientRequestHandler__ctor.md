# ClientRequestHandler Constructor (String, String, Action(ClientRequestInfo), Boolean, String[])
 

Initializes a new instance of the <a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a> class.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ClientRequestHandler(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> requestCommand,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> requestDescription,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>> handlerMethod,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isAdvertised,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] aliases = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	requestCommand As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	requestDescription As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	handlerMethod As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>),
	isAdvertised As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	Optional aliases As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>() = Nothing
)
```

**C++**<br />
``` C++
public:
ClientRequestHandler(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ requestCommand, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ requestDescription, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>^>^ handlerMethod, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isAdvertised, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ aliases = nullptr
)
```

**F#**<br />
``` F#
new : 
        requestCommand : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        requestDescription : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        handlerMethod : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>> * 
        isAdvertised : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?aliases : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] 
(* Defaults:
        let _aliases = defaultArg aliases null
*)
-> ClientRequestHandler
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceProcess.ClientRequestHandler = function(requestCommand, requestDescription, handlerMethod, isAdvertised, aliases);
```


#### Parameters
&nbsp;<dl><dt>requestCommand</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Command text that the <a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a> will process.</dd><dt>requestDescription</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Description of the <a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a>.</dd><dt>handlerMethod</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>)<br /><a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> method that will be invoked for processing the *requestCommand*.</dd><dt>isAdvertised</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the <a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a> is to be published by the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>; otherwise false.</dd><dt>aliases (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Optional alias names to command.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler Class</a><br /><a href="Overload_GSF_ServiceProcess_ClientRequestHandler__ctor">ClientRequestHandler Overload</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />