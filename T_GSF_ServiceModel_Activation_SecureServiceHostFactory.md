# SecureServiceHostFactory Class
 

A service host factory for WCF Services that enables role-based security using <a href="http://msdn2.microsoft.com/en-us/library/ms583255" target="_blank">IAuthorizationPolicy</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/aa345749" target="_blank">System.ServiceModel.Activation.ServiceHostFactoryBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms596415" target="_blank">System.ServiceModel.Activation.ServiceHostFactory</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.ServiceModel.Activation.SecureServiceHostFactory<br />
**Namespace:**&nbsp;<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class SecureServiceHostFactory : <a href="http://msdn2.microsoft.com/en-us/library/ms596415" target="_blank">ServiceHostFactory</a>
```

**VB**<br />
``` VB
Public Class SecureServiceHostFactory
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/ms596415" target="_blank">ServiceHostFactory</a>
```

**C++**<br />
``` C++
public ref class SecureServiceHostFactory : public <a href="http://msdn2.microsoft.com/en-us/library/ms596415" target="_blank">ServiceHostFactory</a>
```

**F#**<br />
``` F#
type SecureServiceHostFactory =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/ms596415" target="_blank">ServiceHostFactory</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceModel.Activation.SecureServiceHostFactory = function();

Type.createClass(
	'GSF.ServiceModel.Activation.SecureServiceHostFactory',
	<a href="http://msdn2.microsoft.com/en-us/library/ms596415" target="_blank">ServiceHostFactory</a>);
```

The SecureServiceHostFactory type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_Activation_SecureServiceHostFactory__ctor">SecureServiceHostFactory()</a></td><td>
Initializes a new instance of the SecureServiceHostFactory class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_Activation_SecureServiceHostFactory__ctor_1">SecureServiceHostFactory(String)</a></td><td>
Initializes a new instance of the SecureServiceHostFactory class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_Activation_SecureServiceHostFactory__ctor_2">SecureServiceHostFactory(String, String)</a></td><td>
Initializes a new instance of the SecureServiceHostFactory class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_Activation_SecureServiceHostFactory__ctor_3">SecureServiceHostFactory(String, String, List(IEndpointBehavior), List(IServiceBehavior))</a></td><td>
Initializes a new instance of the SecureServiceHostFactory class.</td></tr></table>&nbsp;
<a href="#secureservicehostfactory-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_Activation_SecureServiceHostFactory_AuthorizationPolicy">AuthorizationPolicy</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/ms583255" target="_blank">IAuthorizationPolicy</a> used for securing the service.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_Activation_SecureServiceHostFactory_DisableSecurity">DisableSecurity</a></td><td>
Gets or sets a boolean value that indicates whether security on the service is to be disabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_Activation_SecureServiceHostFactory_EndpointBehaviors">EndpointBehaviors</a></td><td>
Gets or sets the list of endpoint behaviors added to the services created</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_Activation_SecureServiceHostFactory_PublishMetadata">PublishMetadata</a></td><td>
Gets or sets a boolean value that indicates whether service meta-data is to be published.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_Activation_SecureServiceHostFactory_ServiceBehaviors">ServiceBehaviors</a></td><td>
Gets or sets the list of service behaviors added to the services created</td></tr></table>&nbsp;
<a href="#secureservicehostfactory-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/aa344725" target="_blank">CreateServiceHost(String, Uri[])</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a> with specific base addresses and initializes it with specified data.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms596415" target="_blank">ServiceHostFactory</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceModel_Activation_SecureServiceHostFactory_CreateServiceHost">CreateServiceHost(Type, Uri[])</a></td><td>
Creates a new <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a> from the URI.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms554316" target="_blank">ServiceHostFactory.CreateServiceHost(Type, Uri[])</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#secureservicehostfactory-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#secureservicehostfactory-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation Namespace</a><br />