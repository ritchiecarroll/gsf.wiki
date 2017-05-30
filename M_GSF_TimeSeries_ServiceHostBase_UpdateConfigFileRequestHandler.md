# ServiceHostBase.UpdateConfigFileRequestHandler Method 
 

Updates an option in the configuration file.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void UpdateConfigFileRequestHandler(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> requestInfo
)
```

**VB**<br />
``` VB
Protected Overridable Sub UpdateConfigFileRequestHandler ( 
	requestInfo As <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>
)
```

**C++**<br />
``` C++
protected:
virtual void UpdateConfigFileRequestHandler(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>^ requestInfo
)
```

**F#**<br />
``` F#
abstract UpdateConfigFileRequestHandler : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> -> unit 
override UpdateConfigFileRequestHandler : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function UpdateConfigFileRequestHandler(requestInfo);
```


#### Parameters
&nbsp;<dl><dt>requestInfo</dt><dd>Type: <a href="T_GSF_ServiceProcess_ClientRequestInfo">GSF.ServiceProcess.ClientRequestInfo</a><br /><a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> instance containing the client request.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ServiceHostBase">ServiceHostBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />