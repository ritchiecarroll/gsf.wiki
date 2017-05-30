# ZeroMQServer.OnSendClientDataException Method 
 

Raises the <a href="E_GSF_Communication_ServerBase_SendClientDataException">SendClientDataException</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void OnSendClientDataException(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID,
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> ex
)
```

**VB**<br />
``` VB
Protected Overrides Sub OnSendClientDataException ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	ex As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnSendClientDataException(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID, 
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ ex
) override
```

**F#**<br />
``` F#
abstract OnSendClientDataException : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
override OnSendClientDataException : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnSendClientDataException(clientID, ex);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of client to send to <a href="E_GSF_Communication_ServerBase_SendClientDataException">SendClientDataException</a> event.</dd><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />Exception to send to <a href="E_GSF_Communication_ServerBase_SendClientDataException">SendClientDataException</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_ZeroMQServer">ZeroMQServer Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />