# ServiceHelper.SendResponse Method (Guid, ServiceResponse, Boolean)
 

Sends the specified *response* to the specified *client* only.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SendResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> client,
	<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> response,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> async
)
```

**VB**<br />
``` VB
Public Sub SendResponse ( 
	client As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	response As <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>,
	async As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
void SendResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> client, 
	<a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a>^ response, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> async
)
```

**F#**<br />
``` F#
member SendResponse : 
        client : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        response : <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> * 
        async : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function SendResponse(client, response, async);
```


#### Parameters
&nbsp;<dl><dt>client</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of the client to whom the *response* is to be sent.</dd><dt>response</dt><dd>Type: <a href="T_GSF_ServiceProcess_ServiceResponse">GSF.ServiceProcess.ServiceResponse</a><br />The <a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a> to be sent to the *client*.</dd><dt>async</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag to determine whether to wait for the send operations to complete.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="Overload_GSF_ServiceProcess_ServiceHelper_SendResponse">SendResponse Overload</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />