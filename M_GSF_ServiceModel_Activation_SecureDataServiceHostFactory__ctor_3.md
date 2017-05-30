# SecureDataServiceHostFactory Constructor (List(IServiceBehavior), List(IEndpointBehavior))
 

Initializes a new instance of the <a href="T_GSF_ServiceModel_Activation_SecureDataServiceHostFactory">SecureDataServiceHostFactory</a> class.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SecureDataServiceHostFactory(
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>> serviceBehaviors,
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599102" target="_blank">IEndpointBehavior</a>> endpointBehaviors
)
```

**VB**<br />
``` VB
Public Sub New ( 
	serviceBehaviors As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>),
	endpointBehaviors As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/ms599102" target="_blank">IEndpointBehavior</a>)
)
```

**C++**<br />
``` C++
public:
SecureDataServiceHostFactory(
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>^>^ serviceBehaviors, 
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599102" target="_blank">IEndpointBehavior</a>^>^ endpointBehaviors
)
```

**F#**<br />
``` F#
new : 
        serviceBehaviors : <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>> * 
        endpointBehaviors : <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599102" target="_blank">IEndpointBehavior</a>> -> SecureDataServiceHostFactory
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceModel.Activation.SecureDataServiceHostFactory = function(serviceBehaviors, endpointBehaviors);
```


#### Parameters
&nbsp;<dl><dt>serviceBehaviors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">System.Collections.Generic.List</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>)<br />A collection of service behaviors that will be applied to newly created services.</dd><dt>endpointBehaviors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">System.Collections.Generic.List</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms599102" target="_blank">IEndpointBehavior</a>)<br />A collection of endpoint behaviors that will be applied to newly created endpoints.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceModel_Activation_SecureDataServiceHostFactory">SecureDataServiceHostFactory Class</a><br /><a href="Overload_GSF_ServiceModel_Activation_SecureDataServiceHostFactory__ctor">SecureDataServiceHostFactory Overload</a><br /><a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation Namespace</a><br />