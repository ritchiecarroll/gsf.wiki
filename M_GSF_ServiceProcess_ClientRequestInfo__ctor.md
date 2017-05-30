# ClientRequestInfo Constructor 
 

Initializes a new instance of the <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> class.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ClientRequestInfo(
	<a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> sender,
	<a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> request
)
```

**VB**<br />
``` VB
Public Sub New ( 
	sender As <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a>,
	request As <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>
)
```

**C++**<br />
``` C++
public:
ClientRequestInfo(
	<a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a>^ sender, 
	<a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>^ request
)
```

**F#**<br />
``` F#
new : 
        sender : <a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> * 
        request : <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> -> ClientRequestInfo
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceProcess.ClientRequestInfo = function(sender, request);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="T_GSF_ServiceProcess_ClientInfo">GSF.ServiceProcess.ClientInfo</a><br /><a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a> object of the *request* sender.</dd><dt>request</dt><dd>Type: <a href="T_GSF_ServiceProcess_ClientRequest">GSF.ServiceProcess.ClientRequest</a><br /><a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> object sent by the *sender*.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />