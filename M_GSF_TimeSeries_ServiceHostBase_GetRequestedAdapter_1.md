# ServiceHostBase.GetRequestedAdapter Method (ClientRequestInfo, IAdapterCollection)
 

Gets requested <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> and its containing <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> GetRequestedAdapter(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> requestInfo,
	out <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a> collection
)
```

**VB**<br />
``` VB
Protected Overridable Function GetRequestedAdapter ( 
	requestInfo As <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef collection As <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>
) As <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>^ GetRequestedAdapter(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>^ requestInfo, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>^% collection
)
```

**F#**<br />
``` F#
abstract GetRequestedAdapter : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> * 
        collection : <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a> byref -> <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> 
override GetRequestedAdapter : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> * 
        collection : <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a> byref -> <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> 
```

**JavaScript**<br />
``` JavaScript
function GetRequestedAdapter(requestInfo, collection);
```


#### Parameters
&nbsp;<dl><dt>requestInfo</dt><dd>Type: <a href="T_GSF_ServiceProcess_ClientRequestInfo">GSF.ServiceProcess.ClientRequestInfo</a><br /><a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> instance containing the client request.</dd><dt>collection</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">GSF.TimeSeries.Adapters.IAdapterCollection</a><br />Containing <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a> for <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a><br />Requested <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ServiceHostBase">ServiceHostBase Class</a><br /><a href="Overload_GSF_TimeSeries_ServiceHostBase_GetRequestedAdapter">GetRequestedAdapter Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />