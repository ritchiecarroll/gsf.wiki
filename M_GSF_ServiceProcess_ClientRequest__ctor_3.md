# ClientRequest Constructor (String, Arguments)
 

Initializes a new instance of the <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> class.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ClientRequest(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> command,
	<a href="T_GSF_Console_Arguments">Arguments</a> arguments
)
```

**VB**<br />
``` VB
Public Sub New ( 
	command As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	arguments As <a href="T_GSF_Console_Arguments">Arguments</a>
)
```

**C++**<br />
``` C++
public:
ClientRequest(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ command, 
	<a href="T_GSF_Console_Arguments">Arguments</a>^ arguments
)
```

**F#**<br />
``` F#
new : 
        command : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        arguments : <a href="T_GSF_Console_Arguments">Arguments</a> -> ClientRequest
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceProcess.ClientRequest = function(command, arguments);
```


#### Parameters
&nbsp;<dl><dt>command</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Command text for the <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>.</dd><dt>arguments</dt><dd>Type: <a href="T_GSF_Console_Arguments">GSF.Console.Arguments</a><br /><a href="P_GSF_ServiceProcess_ClientRequest_Arguments">Arguments</a> for the *command*.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest Class</a><br /><a href="Overload_GSF_ServiceProcess_ClientRequest__ctor">ClientRequest Overload</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />