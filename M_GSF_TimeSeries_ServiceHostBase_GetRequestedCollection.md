# ServiceHostBase.GetRequestedCollection Method 
 

Gets requested <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a> GetRequestedCollection(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> requestInfo
)
```

**VB**<br />
``` VB
Protected Overridable Function GetRequestedCollection ( 
	requestInfo As <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>
) As <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>^ GetRequestedCollection(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>^ requestInfo
)
```

**F#**<br />
``` F#
abstract GetRequestedCollection : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> -> <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a> 
override GetRequestedCollection : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> -> <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a> 
```

**JavaScript**<br />
``` JavaScript
function GetRequestedCollection(requestInfo);
```


#### Parameters
&nbsp;<dl><dt>requestInfo</dt><dd>Type: <a href="T_GSF_ServiceProcess_ClientRequestInfo">GSF.ServiceProcess.ClientRequestInfo</a><br /><a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> instance containing the client request.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a><br />Requested <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ServiceHostBase">ServiceHostBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />