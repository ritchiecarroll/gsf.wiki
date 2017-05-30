# ServiceHostBase.AuthenticateRequestHandler Method 
 

Attempts to authenticate or re-authenticate to network shares.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void AuthenticateRequestHandler(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> requestInfo
)
```

**VB**<br />
``` VB
Protected Overridable Sub AuthenticateRequestHandler ( 
	requestInfo As <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>
)
```

**C++**<br />
``` C++
protected:
virtual void AuthenticateRequestHandler(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>^ requestInfo
)
```

**F#**<br />
``` F#
abstract AuthenticateRequestHandler : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> -> unit 
override AuthenticateRequestHandler : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function AuthenticateRequestHandler(requestInfo);
```


#### Parameters
&nbsp;<dl><dt>requestInfo</dt><dd>Type: <a href="T_GSF_ServiceProcess_ClientRequestInfo">GSF.ServiceProcess.ClientRequestInfo</a><br /><a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> instance containing the client request.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ServiceHostBase">ServiceHostBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />