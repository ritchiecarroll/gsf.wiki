# TcpServer.OnReceiveClientDataException Method (Guid, SocketException)
 

Raises the <a href="E_GSF_Communication_ServerBase_ReceiveClientDataException">ReceiveClientDataException</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnReceiveClientDataException(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID,
	<a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">SocketException</a> ex
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnReceiveClientDataException ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	ex As <a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">SocketException</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceiveClientDataException(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID, 
	<a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">SocketException</a>^ ex
)
```

**F#**<br />
``` F#
abstract OnReceiveClientDataException : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">SocketException</a> -> unit 
override OnReceiveClientDataException : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">SocketException</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceiveClientDataException(clientID, ex);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of client to send to <a href="E_GSF_Communication_ServerBase_ReceiveClientDataException">ReceiveClientDataException</a> event.</dd><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">System.Net.Sockets.SocketException</a><br />Exception to send to <a href="E_GSF_Communication_ServerBase_ReceiveClientDataException">ReceiveClientDataException</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_TcpServer">TcpServer Class</a><br /><a href="Overload_GSF_Communication_TcpServer_OnReceiveClientDataException">OnReceiveClientDataException Overload</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />