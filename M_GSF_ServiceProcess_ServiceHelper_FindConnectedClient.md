# ServiceHelper.FindConnectedClient Method 
 

Returns the <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> object for the specified *clientID*.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> FindConnectedClient(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID
)
```

**VB**<br />
``` VB
Public Function FindConnectedClient ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a>^ FindConnectedClient(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID
)
```

**F#**<br />
``` F#
member FindConnectedClient : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> 

```

**JavaScript**<br />
``` JavaScript
function FindConnectedClient(clientID);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of the client whose <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> object is to be retrieved.</dd></dl>

#### Return Value
Type: <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a><br /><a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> object if found; otherwise null.

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />