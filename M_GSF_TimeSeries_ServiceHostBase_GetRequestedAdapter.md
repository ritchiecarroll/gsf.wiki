# ServiceHostBase.GetRequestedAdapter Method (ClientRequestInfo)
 

Gets requested <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> GetRequestedAdapter(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> requestInfo
)
```

**VB**<br />
``` VB
Protected Overridable Function GetRequestedAdapter ( 
	requestInfo As <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>
) As <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>^ GetRequestedAdapter(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>^ requestInfo
)
```

**F#**<br />
``` F#
abstract GetRequestedAdapter : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> -> <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> 
override GetRequestedAdapter : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> -> <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> 
```

**JavaScript**<br />
``` JavaScript
function GetRequestedAdapter(requestInfo);
```


#### Parameters
&nbsp;<dl><dt>requestInfo</dt><dd>Type: <a href="T_GSF_ServiceProcess_ClientRequestInfo">GSF.ServiceProcess.ClientRequestInfo</a><br /><a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> instance containing the client request.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a><br />Requested <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ServiceHostBase">ServiceHostBase Class</a><br /><a href="Overload_GSF_TimeSeries_ServiceHostBase_GetRequestedAdapter">GetRequestedAdapter Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />