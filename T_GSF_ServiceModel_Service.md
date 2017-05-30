# Service Class
 

Defines helper methods related to WCF-based web services.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.ServiceModel.Service<br />
**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Service
```

**VB**<br />
``` VB
Public NotInheritable Class Service
```

**C++**<br />
``` C++
public ref class Service abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Service =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceModel.Service = function();

Type.createClass(
	'GSF.ServiceModel.Service');
```

The Service type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ServiceModel_Service_CreateServiceBinding">CreateServiceBinding</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/ms405791" target="_blank">Binding</a> based on the specified *address*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ServiceModel_Service_GetAuthenticationSchemes">GetAuthenticationSchemes</a></td><td>
Gets the security setting of the hosting environment (For example: IIS web site or virtual directory).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ServiceModel_Service_GetServiceContract">GetServiceContract</a></td><td>
Gets the contract that the service implements.</td></tr></table>&nbsp;
<a href="#service-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />