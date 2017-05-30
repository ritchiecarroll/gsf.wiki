# HubClientBase Class
 

Represents a base class implementation for <a href="T_GSF_Web_Hubs_IHubClient">IHubClient</a> implementations.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Web.Hubs.HubClientBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Web_Hubs_DataContextHubClient">GSF.Web.Hubs.DataContextHubClient</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class HubClientBase : <a href="T_GSF_Web_Hubs_IHubClient">IHubClient</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public MustInherit Class HubClientBase
	Implements <a href="T_GSF_Web_Hubs_IHubClient">IHubClient</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class HubClientBase abstract : <a href="T_GSF_Web_Hubs_IHubClient">IHubClient</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type HubClientBase =  
    class
        interface <a href="T_GSF_Web_Hubs_IHubClient">IHubClient</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hubs.HubClientBase = function();

Type.createClass(
	'GSF.Web.Hubs.HubClientBase',
	null,
	<a href="T_GSF_Web_Hubs_IHubClient">GSF.Web.Hubs.IHubClient</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The HubClientBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_HubClientBase__ctor">HubClientBase</a></td><td>
Initializes a new instance of the HubClientBase class</td></tr></table>&nbsp;
<a href="#hubclientbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_HubClientBase_ClientScript">ClientScript</a></td><td>
Gets reference to SignalR hub client browser DOM functionality.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_HubClientBase_ConnectionID">ConnectionID</a></td><td>
Gets or sets the connection ID of the calling client.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_HubClientBase_HubInstance">HubInstance</a></td><td>
Gets or sets reference to SignalR hub instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_HubClientBase_LogExceptionFunction">LogExceptionFunction</a></td><td>
Gets or sets delegate to use to log exception messages.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_HubClientBase_LogStatusMessageFunction">LogStatusMessageFunction</a></td><td>
Gets or sets delegate to use to log status messages.</td></tr></table>&nbsp;
<a href="#hubclientbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hubs_HubClientBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the HubClientBase object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_HubClientBase_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the HubClientBase object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_HubClientBase_LogException">LogException</a></td><td>
Logs an exception to hub client and any provided log exception delegate.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_HubClientBase_LogStatusMessage">LogStatusMessage</a></td><td>
Logs a status message to hub client and any provided log status message delegate.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#hubclientbase-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#hubclientbase-class">Back to Top</a>

## Remarks
This base class is useful for defining classes that should persist per SignalR session.

## See Also


#### Reference
<a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />