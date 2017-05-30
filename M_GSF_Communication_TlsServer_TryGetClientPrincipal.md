# TlsServer.TryGetClientPrincipal Method 
 

Gets the <a href="http://msdn2.microsoft.com/en-us/library/sh5x3s59" target="_blank">WindowsPrincipal</a> object associated with the specified client ID.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetClientPrincipal(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID,
	out <a href="http://msdn2.microsoft.com/en-us/library/sh5x3s59" target="_blank">WindowsPrincipal</a> clientPrincipal
)
```

**VB**<br />
``` VB
Public Function TryGetClientPrincipal ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef clientPrincipal As <a href="http://msdn2.microsoft.com/en-us/library/sh5x3s59" target="_blank">WindowsPrincipal</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetClientPrincipal(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/sh5x3s59" target="_blank">WindowsPrincipal</a>^% clientPrincipal
)
```

**F#**<br />
``` F#
member TryGetClientPrincipal : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        clientPrincipal : <a href="http://msdn2.microsoft.com/en-us/library/sh5x3s59" target="_blank">WindowsPrincipal</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryGetClientPrincipal(clientID, clientPrincipal);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of the client.</dd><dt>clientPrincipal</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/sh5x3s59" target="_blank">System.Security.Principal.WindowsPrincipal</a><br />The principal of the client.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/sh5x3s59" target="_blank">WindowsPrincipal</a> object.

## See Also


#### Reference
<a href="T_GSF_Communication_TlsServer">TlsServer Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />