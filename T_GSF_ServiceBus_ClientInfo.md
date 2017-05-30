# ClientInfo Class
 

Represents information about a client connected to the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> to produce/consume <a href="T_GSF_ServiceBus_Message">Message</a>s.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.ServiceBus.ClientInfo<br />
**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>]
public class ClientInfo
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>>
Public Class ClientInfo
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>]
public ref class ClientInfo
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>>]
type ClientInfo =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceBus.ClientInfo = function();

Type.createClass(
	'GSF.ServiceBus.ClientInfo');
```

The ClientInfo type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ClientInfo_Equals">Equals</a></td><td>
Determines if the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current ClientInfo object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_ClientInfo_GetHashCode">GetHashCode</a></td><td>
Gets a hash value for the current ClientInfo object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#clientinfo-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_ClientInfo_ConnectedAt">ConnectedAt</a></td><td>
Gets or sets the UTC <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> when the client connected to the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_ClientInfo_MessagesConsumed">MessagesConsumed</a></td><td>
Gets or sets the total number of <a href="T_GSF_ServiceBus_Message">Message</a>s consumed by the client.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_ClientInfo_MessagesProduced">MessagesProduced</a></td><td>
Gets or sets the total number of <a href="T_GSF_ServiceBus_Message">Message</a>s produced by the client.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_ClientInfo_OperationContext">OperationContext</a></td><td>
Gets or sets the <a href="F_GSF_ServiceBus_ClientInfo_OperationContext">OperationContext</a> object of the client.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_ClientInfo_SessionId">SessionId</a></td><td>
Gets or sets the session identifier of the client.</td></tr></table>&nbsp;
<a href="#clientinfo-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#clientinfo-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />