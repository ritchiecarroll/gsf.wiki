# ServiceHelper.OnReceivedClientRequest Method 
 

Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_ReceivedClientRequest">ReceivedClientRequest</a> event.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnReceivedClientRequest(
	<a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> request,
	<a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> requestSender
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnReceivedClientRequest ( 
	request As <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>,
	requestSender As <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceivedClientRequest(
	<a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>^ request, 
	<a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a>^ requestSender
)
```

**F#**<br />
``` F#
abstract OnReceivedClientRequest : 
        request : <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> * 
        requestSender : <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> -> unit 
override OnReceivedClientRequest : 
        request : <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> * 
        requestSender : <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceivedClientRequest(request, requestSender);
```


#### Parameters
&nbsp;<dl><dt>request</dt><dd>Type: <a href="T_GSF_ServiceProcess_ClientRequest">GSF.ServiceProcess.ClientRequest</a><br />The <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> that was received.</dd><dt>requestSender</dt><dd>Type: <a href="T_GSF_ServiceProcess_ClientInfo">GSF.ServiceProcess.ClientInfo</a><br />The <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> object of the *request* sender.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />