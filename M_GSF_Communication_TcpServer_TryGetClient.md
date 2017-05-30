# TcpServer.TryGetClient Method 
 

Gets the <a href="T_GSF_Communication_TransportProvider_1">TransportProvider(T)</a> object associated with the specified client ID.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetClient(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID,
	out <a href="T_GSF_Communication_TransportProvider_1">TransportProvider</a><<a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a>> tcpClient
)
```

**VB**<br />
``` VB
Public Function TryGetClient ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef tcpClient As <a href="T_GSF_Communication_TransportProvider_1">TransportProvider</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a>)
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetClient(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_Communication_TransportProvider_1">TransportProvider</a><<a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a>^>^% tcpClient
)
```

**F#**<br />
``` F#
member TryGetClient : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        tcpClient : <a href="T_GSF_Communication_TransportProvider_1">TransportProvider</a><<a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a>> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryGetClient(clientID, tcpClient);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of the client.</dd><dt>tcpClient</dt><dd>Type: <a href="T_GSF_Communication_TransportProvider_1">GSF.Communication.TransportProvider</a>(<a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a>)<br />The TCP client.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />A <a href="T_GSF_Communication_TransportProvider_1">TransportProvider(T)</a> object.

## See Also


#### Reference
<a href="T_GSF_Communication_TcpServer">TcpServer Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />