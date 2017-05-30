# ClientHelper.PretendRequest Method 
 

Returns an <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> object for the specified *requestCommand* that can be used to invoke <a href="P_GSF_ServiceProcess_ServiceHelper_ClientRequestHandlers">ClientRequestHandlers</a> manually as if the request was sent by a <a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper</a> remotely.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> PretendRequest(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> requestCommand
)
```

**VB**<br />
``` VB
Public Shared Function PretendRequest ( 
	requestCommand As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>^ PretendRequest(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ requestCommand
)
```

**F#**<br />
``` F#
static member PretendRequest : 
        requestCommand : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.ServiceProcess.ClientHelper.PretendRequest = function(requestCommand);
```


#### Parameters
&nbsp;<dl><dt>requestCommand</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Command for which an <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> object is to be created.</dd></dl>

#### Return Value
Type: <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a><br />An <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> object.

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />