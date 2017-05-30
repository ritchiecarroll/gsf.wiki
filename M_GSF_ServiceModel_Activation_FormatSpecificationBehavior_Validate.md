# FormatSpecificationBehavior.Validate Method 
 

Implement to confirm that the endpoint meets some intended criteria.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Validate(
	<a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> endpoint
)
```

**VB**<br />
``` VB
Public Sub Validate ( 
	endpoint As <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a>
)
```

**C++**<br />
``` C++
public:
virtual void Validate(
	<a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a>^ endpoint
) sealed
```

**F#**<br />
``` F#
abstract Validate : 
        endpoint : <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> -> unit 
override Validate : 
        endpoint : <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">ServiceEndpoint</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Validate(endpoint);
```


#### Parameters
&nbsp;<dl><dt>endpoint</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms522171" target="_blank">System.ServiceModel.Description.ServiceEndpoint</a><br />The endpoint to validate.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms576769" target="_blank">IEndpointBehavior.Validate(ServiceEndpoint)</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceModel_Activation_FormatSpecificationBehavior">FormatSpecificationBehavior Class</a><br /><a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation Namespace</a><br />