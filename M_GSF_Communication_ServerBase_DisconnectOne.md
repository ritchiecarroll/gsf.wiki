# ServerBase.DisconnectOne Method 
 

When overridden in a derived class, disconnects a connected client.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract void DisconnectOne(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID
)
```

**VB**<br />
``` VB
Public MustOverride Sub DisconnectOne ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
)
```

**C++**<br />
``` C++
public:
virtual void DisconnectOne(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID
) abstract
```

**F#**<br />
``` F#
abstract DisconnectOne : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function DisconnectOne(clientID);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of the client to be disconnected.</dd></dl>

#### Implements
<a href="M_GSF_Communication_IServer_DisconnectOne">IServer.DisconnectOne(Guid)</a><br />

## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />