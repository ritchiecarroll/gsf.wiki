# FormatSpecificationInspector Class
 

Message inspector intended to be attached to WCF REST endpoints. Examines incoming requests for "application/json" in the "Accept" header, and sets the response format to Json when present.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.ServiceModel.Activation.FormatSpecificationInspector<br />
**Namespace:**&nbsp;<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class FormatSpecificationInspector : <a href="http://msdn2.microsoft.com/en-us/library/ms599822" target="_blank">IDispatchMessageInspector</a>
```

**VB**<br />
``` VB
Public Class FormatSpecificationInspector
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ms599822" target="_blank">IDispatchMessageInspector</a>
```

**C++**<br />
``` C++
public ref class FormatSpecificationInspector : <a href="http://msdn2.microsoft.com/en-us/library/ms599822" target="_blank">IDispatchMessageInspector</a>
```

**F#**<br />
``` F#
type FormatSpecificationInspector =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms599822" target="_blank">IDispatchMessageInspector</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceModel.Activation.FormatSpecificationInspector = function();

Type.createClass(
	'GSF.ServiceModel.Activation.FormatSpecificationInspector',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/ms599822" target="_blank">IDispatchMessageInspector</a>);
```

The FormatSpecificationInspector type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_Activation_FormatSpecificationInspector__ctor">FormatSpecificationInspector</a></td><td>
Initializes a new instance of the FormatSpecificationInspector class</td></tr></table>&nbsp;
<a href="#formatspecificationinspector-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_Activation_FormatSpecificationInspector_AfterReceiveRequest">AfterReceiveRequest</a></td><td>
Called after an inbound message has been received but before the message is dispatched to the intended operation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_Activation_FormatSpecificationInspector_BeforeSendReply">BeforeSendReply</a></td><td>
Called after the operation has returned but before the reply message is sent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
<a href="#formatspecificationinspector-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#formatspecificationinspector-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation Namespace</a><br />