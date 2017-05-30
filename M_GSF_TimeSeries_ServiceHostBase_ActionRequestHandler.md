# ServiceHostBase.ActionRequestHandler Method 
 

Generic adapter request handler.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void ActionRequestHandler(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> requestInfo,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>> adapterAction
)
```

**VB**<br />
``` VB
Protected Overridable Sub ActionRequestHandler ( 
	requestInfo As <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>,
	adapterAction As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void ActionRequestHandler(
	<a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a>^ requestInfo, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>^>^ adapterAction
)
```

**F#**<br />
``` F#
abstract ActionRequestHandler : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> * 
        adapterAction : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>> -> unit 
override ActionRequestHandler : 
        requestInfo : <a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> * 
        adapterAction : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ActionRequestHandler(requestInfo, adapterAction);
```


#### Parameters
&nbsp;<dl><dt>requestInfo</dt><dd>Type: <a href="T_GSF_ServiceProcess_ClientRequestInfo">GSF.ServiceProcess.ClientRequestInfo</a><br /><a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a> instance containing the client request.</dd><dt>adapterAction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>)<br />Action to perform on <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ServiceHostBase">ServiceHostBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />