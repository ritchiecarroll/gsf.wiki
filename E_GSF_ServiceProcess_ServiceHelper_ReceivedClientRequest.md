# ServiceHelper.ReceivedClientRequest Event
 

Occurs when a request is received from one of the <a href="P_GSF_ServiceProcess_ServiceHelper_RemoteClients">RemoteClients</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>>> ReceivedClientRequest
```

**VB**<br />
``` VB
Public Event ReceivedClientRequest As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_2">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>^>^>^ ReceivedClientRequest {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member ReceivedClientRequest : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_ReceivedClientRequest(value);
function remove_ReceivedClientRequest(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_2">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>))

## Remarks
<a href="F_GSF_EventArgs_2_Argument1">Argument1</a> is the ID of the remote client that sent the request.<br /><a href="F_GSF_EventArgs_2_Argument2">Argument2</a> is the <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> sent by the remote client.

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />