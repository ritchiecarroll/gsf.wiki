# FormatSpecificationBehavior.ApplyClientBehavior Method 
 

Implements a modification or extension of the client across an endpoint.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ApplyClientBehavior(
	<a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> endpoint,
	<a href="http://msdn2.microsoft.com/en-us/library/ms522352" target="_blank">ClientRuntime</a> clientRuntime
)
```

**VB**<br />
``` VB
Public Sub ApplyClientBehavior ( 
	endpoint As <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a>,
	clientRuntime As <a href="http://msdn2.microsoft.com/en-us/library/ms522352" target="_blank">ClientRuntime</a>
)
```

**C++**<br />
``` C++
public:
virtual void ApplyClientBehavior(
	<a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a>^ endpoint, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms522352" target="_blank">ClientRuntime</a>^ clientRuntime
) sealed
```

**F#**<br />
``` F#
abstract ApplyClientBehavior : 
        endpoint : <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> * 
        clientRuntime : <a href="http://msdn2.microsoft.com/en-us/library/ms522352" target="_blank">ClientRuntime</a> -> unit 
override ApplyClientBehavior : 
        endpoint : <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> * 
        clientRuntime : <a href="http://msdn2.microsoft.com/en-us/library/ms522352" target="_blank">ClientRuntime</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ApplyClientBehavior(endpoint, clientRuntime);
```


#### Parameters
&nbsp;<dl><dt>endpoint</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">System.ServiceModel.Description.ServiceEndpoint</a><br />The endpoint that is to be customized.</dd><dt>clientRuntime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms522352" target="_blank">System.ServiceModel.Dispatcher.ClientRuntime</a><br />The client runtime to be customized.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms576767" target="_blank">IEndpointBehavior.ApplyClientBehavior(ServiceEndpoint, ClientRuntime)</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceModel_Activation_FormatSpecificationBehavior">FormatSpecificationBehavior Class</a><br /><a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation Namespace</a><br />