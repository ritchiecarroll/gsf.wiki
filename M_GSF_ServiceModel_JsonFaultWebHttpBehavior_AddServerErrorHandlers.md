# JsonFaultWebHttpBehavior.AddServerErrorHandlers Method 
 

Override this method to change the way errors that occur on the service are handled.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void AddServerErrorHandlers(
	<a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> endpoint,
	<a href="http://msdn2.microsoft.com/en-us/library/ms522618" target="_blank">EndpointDispatcher</a> endpointDispatcher
)
```

**VB**<br />
``` VB
Protected Overrides Sub AddServerErrorHandlers ( 
	endpoint As <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a>,
	endpointDispatcher As <a href="http://msdn2.microsoft.com/en-us/library/ms522618" target="_blank">EndpointDispatcher</a>
)
```

**C++**<br />
``` C++
protected:
virtual void AddServerErrorHandlers(
	<a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a>^ endpoint, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms522618" target="_blank">EndpointDispatcher</a>^ endpointDispatcher
) override
```

**F#**<br />
``` F#
abstract AddServerErrorHandlers : 
        endpoint : <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> * 
        endpointDispatcher : <a href="http://msdn2.microsoft.com/en-us/library/ms522618" target="_blank">EndpointDispatcher</a> -> unit 
override AddServerErrorHandlers : 
        endpoint : <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> * 
        endpointDispatcher : <a href="http://msdn2.microsoft.com/en-us/library/ms522618" target="_blank">EndpointDispatcher</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function AddServerErrorHandlers(endpoint, endpointDispatcher);
```


#### Parameters
&nbsp;<dl><dt>endpoint</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">System.ServiceModel.Description.ServiceEndpoint</a><br />The service endpoint.</dd><dt>endpointDispatcher</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms522618" target="_blank">System.ServiceModel.Dispatcher.EndpointDispatcher</a><br />The endpoint dispatcher.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceModel_JsonFaultWebHttpBehavior">JsonFaultWebHttpBehavior Class</a><br /><a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />