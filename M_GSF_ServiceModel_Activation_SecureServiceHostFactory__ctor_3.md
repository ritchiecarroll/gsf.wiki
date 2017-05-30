# SecureServiceHostFactory Constructor (String, String, List(IEndpointBehavior), List(IServiceBehavior))
 

Initializes a new instance of the <a href="T_GSF_ServiceModel_Activation_SecureServiceHostFactory">SecureServiceHostFactory</a> class.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SecureServiceHostFactory(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> protocol,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> address,
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599102" target="_blank">IEndpointBehavior</a>> endpointBehaviors,
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>> serviceBehaviors
)
```

**VB**<br />
``` VB
Public Sub New ( 
	protocol As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	address As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	endpointBehaviors As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/ms599102" target="_blank">IEndpointBehavior</a>),
	serviceBehaviors As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>)
)
```

**C++**<br />
``` C++
public:
SecureServiceHostFactory(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ protocol, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ address, 
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599102" target="_blank">IEndpointBehavior</a>^>^ endpointBehaviors, 
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>^>^ serviceBehaviors
)
```

**F#**<br />
``` F#
new : 
        protocol : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        address : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        endpointBehaviors : <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599102" target="_blank">IEndpointBehavior</a>> * 
        serviceBehaviors : <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>> -> SecureServiceHostFactory
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceModel.Activation.SecureServiceHostFactory = function(protocol, address, endpointBehaviors, serviceBehaviors);
```


#### Parameters
&nbsp;<dl><dt>protocol</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Protocol used by the service.</dd><dt>address</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Address of the service.</dd><dt>endpointBehaviors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">System.Collections.Generic.List</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms599102" target="_blank">IEndpointBehavior</a>)<br />Endpoint behaviors to be added to the created service.</dd><dt>serviceBehaviors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">System.Collections.Generic.List</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>)<br />Service behaviors to be added to the created service.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceModel_Activation_SecureServiceHostFactory">SecureServiceHostFactory Class</a><br /><a href="Overload_GSF_ServiceModel_Activation_SecureServiceHostFactory__ctor">SecureServiceHostFactory Overload</a><br /><a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation Namespace</a><br />