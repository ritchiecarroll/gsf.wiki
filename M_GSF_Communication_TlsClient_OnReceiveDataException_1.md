# TlsClient.OnReceiveDataException Method (SocketException)
 

Raises the <a href="E_GSF_Communication_ClientBase_ReceiveDataException">ReceiveDataException</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected void OnReceiveDataException(
	<a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">SocketException</a> ex
)
```

**VB**<br />
``` VB
Protected Sub OnReceiveDataException ( 
	ex As <a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">SocketException</a>
)
```

**C++**<br />
``` C++
protected:
void OnReceiveDataException(
	<a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">SocketException</a>^ ex
)
```

**F#**<br />
``` F#
member OnReceiveDataException : 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">SocketException</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function OnReceiveDataException(ex);
```


#### Parameters
&nbsp;<dl><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hsh2dfbb" target="_blank">System.Net.Sockets.SocketException</a><br />Exception to send to <a href="E_GSF_Communication_ClientBase_ReceiveDataException">ReceiveDataException</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_TlsClient">TlsClient Class</a><br /><a href="Overload_GSF_Communication_TlsClient_OnReceiveDataException">OnReceiveDataException Overload</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />