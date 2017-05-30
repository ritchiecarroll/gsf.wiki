# DataContextHubClient Class
 

Represents a SignalR <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a> client session instance of a data context.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Web_Hubs_HubClientBase">GSF.Web.Hubs.HubClientBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Hubs.DataContextHubClient<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class DataContextHubClient : <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a>
```

**VB**<br />
``` VB
Public Class DataContextHubClient
	Inherits <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a>
```

**C++**<br />
``` C++
public ref class DataContextHubClient : public <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a>
```

**F#**<br />
``` F#
type DataContextHubClient =  
    class
        inherit <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hubs.DataContextHubClient = function();

Type.createClass(
	'GSF.Web.Hubs.DataContextHubClient',
	<a href="T_GSF_Web_Hubs_HubClientBase">GSF.Web.Hubs.HubClientBase</a>);
```

The DataContextHubClient type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hubs_DataContextHubClient__ctor">DataContextHubClient</a></td><td>
Creates a new DataContextHubClient.</td></tr></table>&nbsp;
<a href="#datacontexthubclient-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_HubClientBase_ClientScript">ClientScript</a></td><td>
Gets reference to SignalR hub client browser DOM functionality.
 (Inherited from <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_HubClientBase_ConnectionID">ConnectionID</a></td><td>
Gets or sets the connection ID of the calling client.
 (Inherited from <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_HubClientBase_HubInstance">HubInstance</a></td><td>
Gets or sets reference to SignalR hub instance.
 (Inherited from <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_HubClientBase_LogExceptionFunction">LogExceptionFunction</a></td><td>
Gets or sets delegate to use to log exception messages.
 (Inherited from <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_HubClientBase_LogStatusMessageFunction">LogStatusMessageFunction</a></td><td>
Gets or sets delegate to use to log status messages.
 (Inherited from <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_DataContextHubClient_PrimaryKeySessionCache">PrimaryKeySessionCache</a></td><td>
Gets primary key cache for current session.</td></tr></table>&nbsp;
<a href="#datacontexthubclient-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hubs_HubClientBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a> object.
 (Inherited from <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_HubClientBase_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a> object and optionally releases the managed resources.
 (Inherited from <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hubs_DataContextHubClient_GetDataContext">GetDataContext</a></td><td>
Gets a new <a href="T_GSF_Web_Model_DataContext">DataContext</a> instance for the current SignalR hub session, applying any existing primary key caches.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_HubClientBase_LogException">LogException</a></td><td>
Logs an exception to hub client and any provided log exception delegate.
 (Inherited from <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_HubClientBase_LogStatusMessage">LogStatusMessage</a></td><td>
Logs a status message to hub client and any provided log status message delegate.
 (Inherited from <a href="T_GSF_Web_Hubs_HubClientBase">HubClientBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#datacontexthubclient-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#datacontexthubclient-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />