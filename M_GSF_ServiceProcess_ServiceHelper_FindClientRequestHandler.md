# ServiceHelper.FindClientRequestHandler Method 
 

Returns the <a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a> object for the specified *handlerCommand*.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a> FindClientRequestHandler(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> handlerCommand
)
```

**VB**<br />
``` VB
Public Function FindClientRequestHandler ( 
	handlerCommand As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a>^ FindClientRequestHandler(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ handlerCommand
)
```

**F#**<br />
``` F#
member FindClientRequestHandler : 
        handlerCommand : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a> 

```

**JavaScript**<br />
``` JavaScript
function FindClientRequestHandler(handlerCommand);
```


#### Parameters
&nbsp;<dl><dt>handlerCommand</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Request type whose <a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a> object is to be retrieved.</dd></dl>

#### Return Value
Type: <a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a><br /><a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a> object if found; otherwise null.

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />