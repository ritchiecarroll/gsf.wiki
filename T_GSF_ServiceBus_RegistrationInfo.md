# RegistrationInfo Class
 

Represents information about a registration with the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> to produce/consume <a href="T_GSF_ServiceBus_Message">Message</a>s.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.ServiceBus.RegistrationInfo<br />
**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>]
public class RegistrationInfo : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>>
Public Class RegistrationInfo
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>]
public ref class RegistrationInfo : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>>]
type RegistrationInfo =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceBus.RegistrationInfo = function();

Type.createClass(
	'GSF.ServiceBus.RegistrationInfo',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The RegistrationInfo type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_RegistrationInfo_Dispose">Dispose()</a></td><td>
Releases all the resources used by the RegistrationInfo object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceBus_RegistrationInfo_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the RegistrationInfo object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceBus_RegistrationInfo_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the RegistrationInfo object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#registrationinfo-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_Consumers">Consumers</a></td><td>
Gets or sets the list of clients consuming the <a href="T_GSF_ServiceBus_Message">Message</a>s.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_ConsumersLock">ConsumersLock</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/bb300132" target="_blank">ReaderWriterLockSlim</a> to be used for synchronized access to <a href="F_GSF_ServiceBus_RegistrationInfo_Consumers">Consumers</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_LatestMessage">LatestMessage</a></td><td>
Gets or sets the latest <a href="T_GSF_ServiceBus_Message">Message</a> distributed to the subscribers.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_MessageName">MessageName</a></td><td>
Gets or sets the name for <a href="T_GSF_ServiceBus_Message">Message</a>s being produced/consumed.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_MessagesProcessed">MessagesProcessed</a></td><td>
Gets or sets the total number of <a href="T_GSF_ServiceBus_Message">Message</a>s distributed.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_MessagesReceived">MessagesReceived</a></td><td>
Gets or sets the total number of <a href="T_GSF_ServiceBus_Message">Message</a>s received.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_MessageType">MessageType</a></td><td>
Gets or sets the type for <a href="T_GSF_ServiceBus_Message">Message</a>s being produced/consumed.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_Producers">Producers</a></td><td>
Gets or sets the list of clients producing the <a href="T_GSF_ServiceBus_Message">Message</a>s.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_ProducersLock">ProducersLock</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/bb300132" target="_blank">ReaderWriterLockSlim</a> to be used for synchronized access to <a href="F_GSF_ServiceBus_RegistrationInfo_Producers">Producers</a>.</td></tr></table>&nbsp;
<a href="#registrationinfo-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#registrationinfo-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />