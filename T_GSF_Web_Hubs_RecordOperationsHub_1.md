# RecordOperationsHub(*T*) Class
 

Defines a base class for implementing SignalR hubs that need record operations support.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Hubs.RecordOperationsHub(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Web_Security_SecurityHub">GSF.Web.Security.SecurityHub</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class RecordOperationsHub<T> : <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>, 
	<a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
where T : class, <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a>, <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>

```

**VB**<br />
``` VB
Public MustInherit Class RecordOperationsHub(Of T As {Class, <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a>, <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>})
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>
	Implements <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
generic<typename T>
where T : ref class, <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a>, <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>
public ref class RecordOperationsHub abstract : public <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>, 
	<a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type RecordOperationsHub<'T when 'T : not struct and <a href="http://msdn2.microsoft.com/en-us/library/jj918978" target="_blank">IHub</a> and <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>> =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>
        interface <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>, typically inheritor.</dd></dl>&nbsp;
The RecordOperationsHub(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1__ctor">RecordOperationsHub(T)()</a></td><td>
Creates a new RecordOperationsHub(T).</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1__ctor_1">RecordOperationsHub(T)(Action(String, UpdateType), Action(Exception))</a></td><td>
Creates a new RecordOperationsHub(T) with the specified logging functions.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1__ctor_2">RecordOperationsHub(T)(String, Action(String, UpdateType), Action(Exception))</a></td><td>
Creates a new RecordOperationsHub(T) with the specified <a href="P_GSF_Web_Hubs_RecordOperationsHub_1_DataContext">DataContext</a> and logging functions.</td></tr></table>&nbsp;
<a href="#recordoperationshub(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj908513" target="_blank">Clients</a></td><td>
Gets a dynamic object that represents all clients connected to this hub (not hub instance).
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_RecordOperationsHub_1_ClientScript">ClientScript</a></td><td>
Gets reference to SignalR hub client browser DOM functionality.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Web_Hubs_RecordOperationsHub_1_ConnectionCount">ConnectionCount</a></td><td>
Gets the hub connection count.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_RecordOperationsHub_1_ConnectionID">ConnectionID</a></td><td>
Gets active connection ID from current hub context or assigns one to use.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj908515" target="_blank">Context</a></td><td>
Provides information about the calling client.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_RecordOperationsHub_1_DataContext">DataContext</a></td><td>
Gets <a href="T_GSF_Web_Model_DataContext">DataContext</a> created for this RecordOperationsHub(T) instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj908516" target="_blank">Groups</a></td><td>
The group manager for this hub instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_RecordOperationsHub_1_RecordOperationsCache">RecordOperationsCache</a></td><td>
Gets <a href="P_GSF_Web_Hubs_IRecordOperationsHub_RecordOperationsCache">RecordOperationsCache</a> for SignalR hub.</td></tr></table>&nbsp;
<a href="#recordoperationshub(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj890470" target="_blank">Dispose()</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the RecordOperationsHub(T) object and optionally releases the managed resources.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/jj890469" target="_blank">Hub.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1_GetConnectionID">GetConnectionID</a></td><td>
Gets connection ID for active hub context, if any.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1_GetRecordOperationsCache">GetRecordOperationsCache</a></td><td>
Gets statically cached instance of <a href="P_GSF_Web_Hubs_RecordOperationsHub_1_RecordOperationsCache">RecordOperationsCache</a> for RecordOperationsHub(T) instances.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1_LogException">LogException</a></td><td>
Logs an exception to hub client and any provided log exception delegate.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1_LogStatusMessage">LogStatusMessage</a></td><td>
Logs a status message to hub client and any provided log status message delegate.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1_OnConnected">OnConnected</a></td><td>
Called when the connection connects to this hub instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/jj890472" target="_blank">Hub.OnConnected()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1_OnDisconnected">OnDisconnected</a></td><td>
Called when a connection disconnects from this hub gracefully or due to a timeout.
 (Overrides Hub.OnDisconnected(Boolean).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj890493" target="_blank">OnReconnected</a></td><td>
Called when the connection reconnects to this hub instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#recordoperationshub(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#recordoperationshub(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />