# ZeroMQServer.TryGetClient Method 
 

Gets the <a href="T_GSF_Communication_TransportProvider_1">TransportProvider(T)</a> object associated with the specified client ID.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetClient(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID,
	out <a href="T_GSF_Communication_TransportProvider_1">TransportProvider</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>> clientInfo
)
```

**VB**<br />
``` VB
Public Function TryGetClient ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef clientInfo As <a href="T_GSF_Communication_TransportProvider_1">TransportProvider</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>)
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetClient(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_Communication_TransportProvider_1">TransportProvider</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>>^% clientInfo
)
```

**F#**<br />
``` F#
member TryGetClient : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        clientInfo : <a href="T_GSF_Communication_TransportProvider_1">TransportProvider</a><<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryGetClient(clientID, clientInfo);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of the client.</dd><dt>clientInfo</dt><dd>Type: <a href="T_GSF_Communication_TransportProvider_1">GSF.Communication.TransportProvider</a>(<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>)<br />Client information.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if client exists; otherwise, `false`.

## See Also


#### Reference
<a href="T_GSF_Communication_ZeroMQServer">ZeroMQServer Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />