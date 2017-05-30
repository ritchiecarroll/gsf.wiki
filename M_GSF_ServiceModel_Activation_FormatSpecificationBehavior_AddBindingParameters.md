# FormatSpecificationBehavior.AddBindingParameters Method 
 

Implement to pass data at runtime to bindings to support custom behavior.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddBindingParameters(
	<a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> endpoint,
	<a href="http://msdn2.microsoft.com/en-us/library/ms405803" target="_blank">BindingParameterCollection</a> bindingParameters
)
```

**VB**<br />
``` VB
Public Sub AddBindingParameters ( 
	endpoint As <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a>,
	bindingParameters As <a href="http://msdn2.microsoft.com/en-us/library/ms405803" target="_blank">BindingParameterCollection</a>
)
```

**C++**<br />
``` C++
public:
virtual void AddBindingParameters(
	<a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a>^ endpoint, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms405803" target="_blank">BindingParameterCollection</a>^ bindingParameters
) sealed
```

**F#**<br />
``` F#
abstract AddBindingParameters : 
        endpoint : <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> * 
        bindingParameters : <a href="http://msdn2.microsoft.com/en-us/library/ms405803" target="_blank">BindingParameterCollection</a> -> unit 
override AddBindingParameters : 
        endpoint : <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> * 
        bindingParameters : <a href="http://msdn2.microsoft.com/en-us/library/ms405803" target="_blank">BindingParameterCollection</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function AddBindingParameters(endpoint, bindingParameters);
```


#### Parameters
&nbsp;<dl><dt>endpoint</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">System.ServiceModel.Description.ServiceEndpoint</a><br />The endpoint to modify.</dd><dt>bindingParameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms405803" target="_blank">System.ServiceModel.Channels.BindingParameterCollection</a><br />The objects that binding elements require to support the behavior.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms576766" target="_blank">IEndpointBehavior.AddBindingParameters(ServiceEndpoint, BindingParameterCollection)</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceModel_Activation_FormatSpecificationBehavior">FormatSpecificationBehavior Class</a><br /><a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation Namespace</a><br />