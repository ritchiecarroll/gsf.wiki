# ClientHelper.TryParseActionableResponse Method 
 

Attempts to parse an actionable response sent from the service.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryParseActionableResponse(
	<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> serviceResponse,
	out <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sourceCommand,
	out <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> responseSuccess
)
```

**VB**<br />
``` VB
Public Shared Function TryParseActionableResponse ( 
	serviceResponse As <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef sourceCommand As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef responseSuccess As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryParseActionableResponse(
	<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>^ serviceResponse, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^% sourceCommand, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>% responseSuccess
)
```

**F#**<br />
``` F#
static member TryParseActionableResponse : 
        serviceResponse : <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> * 
        sourceCommand : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> byref * 
        responseSuccess : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.ServiceProcess.ClientHelper.TryParseActionableResponse = function(serviceResponse, sourceCommand, responseSuccess);
```


#### Parameters
&nbsp;<dl><dt>serviceResponse</dt><dd>Type: <a href="T_GSF_ServiceProcess_ServiceResponse">GSF.ServiceProcess.ServiceResponse</a><br /><a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> to test for actionable response.</dd><dt>sourceCommand</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Command that invoked *serviceResponse*.</dd><dt>responseSuccess</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Boolean success state of *serviceResponse*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if actionable response was able to be parsed successfully; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />