# ServiceHelper.SendResponse Method (Guid, ServiceResponse)
 

Sends the specified *response* to the specified *client* only.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SendResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> client,
	<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> response
)
```

**VB**<br />
``` VB
Public Sub SendResponse ( 
	client As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	response As <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>
)
```

**C++**<br />
``` C++
public:
void SendResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> client, 
	<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>^ response
)
```

**F#**<br />
``` F#
member SendResponse : 
        client : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        response : <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function SendResponse(client, response);
```


#### Parameters
&nbsp;<dl><dt>client</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of the client to whom the *response* is to be sent.</dd><dt>response</dt><dd>Type: <a href="T_GSF_ServiceProcess_ServiceResponse">GSF.ServiceProcess.ServiceResponse</a><br />The <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> to be sent to the *client*.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="Overload_GSF_ServiceProcess_ServiceHelper_SendResponse">SendResponse Overload</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />