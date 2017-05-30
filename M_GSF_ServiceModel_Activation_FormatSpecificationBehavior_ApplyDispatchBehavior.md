# FormatSpecificationBehavior.ApplyDispatchBehavior Method 
 

Implements a modification or extension of the service across an endpoint.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ApplyDispatchBehavior(
	<a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> endpoint,
	<a href="http://msdn2.microsoft.com/en-us/library/ms522618" target="_blank">EndpointDispatcher</a> endpointDispatcher
)
```

**VB**<br />
``` VB
Public Sub ApplyDispatchBehavior ( 
	endpoint As <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a>,
	endpointDispatcher As <a href="http://msdn2.microsoft.com/en-us/library/ms522618" target="_blank">EndpointDispatcher</a>
)
```

**C++**<br />
``` C++
public:
virtual void ApplyDispatchBehavior(
	<a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a>^ endpoint, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms522618" target="_blank">EndpointDispatcher</a>^ endpointDispatcher
) sealed
```

**F#**<br />
``` F#
abstract ApplyDispatchBehavior : 
        endpoint : <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> * 
        endpointDispatcher : <a href="http://msdn2.microsoft.com/en-us/library/ms522618" target="_blank">EndpointDispatcher</a> -> unit 
override ApplyDispatchBehavior : 
        endpoint : <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> * 
        endpointDispatcher : <a href="http://msdn2.microsoft.com/en-us/library/ms522618" target="_blank">EndpointDispatcher</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ApplyDispatchBehavior(endpoint, endpointDispatcher);
```


#### Parameters
&nbsp;<dl><dt>endpoint</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">System.ServiceModel.Description.ServiceEndpoint</a><br />The endpoint that exposes the contract.</dd><dt>endpointDispatcher</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms522618" target="_blank">System.ServiceModel.Dispatcher.EndpointDispatcher</a><br />The endpoint dispatcher to be modified or extended.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms576768" target="_blank">IEndpointBehavior.ApplyDispatchBehavior(ServiceEndpoint, EndpointDispatcher)</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceModel_Activation_FormatSpecificationBehavior">FormatSpecificationBehavior Class</a><br /><a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation Namespace</a><br />