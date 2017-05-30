# Service.GetServiceContract Method 
 

Gets the contract that the service implements.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> GetServiceContract(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> serviceType
)
```

**VB**<br />
``` VB
Public Shared Function GetServiceContract ( 
	serviceType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ GetServiceContract(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ serviceType
)
```

**F#**<br />
``` F#
static member GetServiceContract : 
        serviceType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.ServiceModel.Service.GetServiceContract = function(serviceType);
```


#### Parameters
&nbsp;<dl><dt>serviceType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br /><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the service.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a><br /><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the service contract if found, otherwise null.

## See Also


#### Reference
<a href="T_GSF_ServiceModel_Service">Service Class</a><br /><a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />