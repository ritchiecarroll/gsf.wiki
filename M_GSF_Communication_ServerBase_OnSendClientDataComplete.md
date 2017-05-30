# ServerBase.OnSendClientDataComplete Method 
 

Raises the <a href="E_GSF_Communication_ServerBase_SendClientDataComplete">SendClientDataComplete</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnSendClientDataComplete(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnSendClientDataComplete ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnSendClientDataComplete(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID
)
```

**F#**<br />
``` F#
abstract OnSendClientDataComplete : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> unit 
override OnSendClientDataComplete : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnSendClientDataComplete(clientID);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of client to send to <a href="E_GSF_Communication_ServerBase_SendClientDataComplete">SendClientDataComplete</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />