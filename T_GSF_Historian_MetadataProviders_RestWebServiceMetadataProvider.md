# RestWebServiceMetadataProvider Class
 

Represents a provider of data to a <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> from a REST (Representational State Transfer) web service.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Adapters_Adapter">GSF.Adapters.Adapter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">GSF.Historian.MetadataProviders.MetadataProviderBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Historian.MetadataProviders.RestWebServiceMetadataProvider<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class RestWebServiceMetadataProvider : <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>
```

**VB**<br />
``` VB
Public Class RestWebServiceMetadataProvider
	Inherits <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>
```

**C++**<br />
``` C++
public ref class RestWebServiceMetadataProvider : public <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>
```

**F#**<br />
``` F#
type RestWebServiceMetadataProvider =  
    class
        inherit <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.MetadataProviders.RestWebServiceMetadataProvider = function();

Type.createClass(
	'GSF.Historian.MetadataProviders.RestWebServiceMetadataProvider',
	<a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">GSF.Historian.MetadataProviders.MetadataProviderBase</a>);
```

The RestWebServiceMetadataProvider type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_MetadataProviders_RestWebServiceMetadataProvider__ctor">RestWebServiceMetadataProvider</a></td><td>
Initializes a new instance of the RestWebServiceMetadataProvider class.</td></tr></table>&nbsp;
<a href="#restwebservicemetadataprovider-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Domain">Domain</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> in which the <a href="T_GSF_Adapters_Adapter">Adapter</a> is executing.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="T_GSF_Adapters_Adapter">Adapter</a> is currently enabled.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_HostFile">HostFile</a></td><td>
Gets or sets the path to the file where the <a href="T_GSF_Adapters_Adapter">Adapter</a> is housed.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_MemoryUsage">MemoryUsage</a></td><td>
Gets the memory utilization of the <a href="T_GSF_Adapters_Adapter">Adapter</a> in bytes if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a>, otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> to be refreshed by the metadata provider.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Name">Name</a></td><td>
Gets the unique identifier of the <a href="T_GSF_Adapters_Adapter">Adapter</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether <a href="T_GSF_Adapters_Adapter">Adapter</a> settings are to be saved to the config file.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_ProcessorUsage">ProcessorUsage</a></td><td>
Gets the % processor utilization of the <a href="T_GSF_Adapters_Adapter">Adapter</a> if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_RefreshInterval">RefreshInterval</a></td><td>
Gets or sets the interval in minutes at which the <a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a> if to be refreshed automatically.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_RefreshTimeout">RefreshTimeout</a></td><td>
Gets or sets the number of seconds to wait for the <a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_Refresh">Refresh()</a> to complete.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_MetadataProviders_RestWebServiceMetadataProvider_ServiceDataFormat">ServiceDataFormat</a></td><td>
Gets or sets the <a href="T_GSF_SerializationFormat">SerializationFormat</a> in which the REST web service exposes the data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_MetadataProviders_RestWebServiceMetadataProvider_ServiceUri">ServiceUri</a></td><td>
Gets or sets the URI where the REST web service is hosted.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which <a href="T_GSF_Adapters_Adapter">Adapter</a> settings are to be saved to the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Status">Status</a></td><td>
Gets the descriptive status of the <a href="T_GSF_Adapters_Adapter">Adapter</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_TypeName">TypeName</a></td><td>
Gets or sets the text representation of the <a href="T_GSF_Adapters_Adapter">Adapter</a>'s <a href="P_GSF_Adapters_Adapter_TypeName">TypeName</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr></table>&nbsp;
<a href="#restwebservicemetadataprovider-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_Adapter_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_Adapters_Adapter">Adapter</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the metadata provider and optionally releases the managed resources.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_Adapters_Adapter">Adapter</a> is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_Initialize">Initialize</a></td><td>
Initializes the metadata provider.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_MetadataProviders_RestWebServiceMetadataProvider_LoadSettings">LoadSettings</a></td><td>
Loads saved RestWebServiceMetadataProvider settings from the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_LoadSettings">MetadataProviderBase.LoadSettings()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnDisposed">OnDisposed</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_Disposed">Disposed</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnExecutionException">OnExecutionException</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_ExecutionException">ExecutionException</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_OnMetadataRefreshComplete">OnMetadataRefreshComplete</a></td><td>
Raises the <a href="E_GSF_Historian_MetadataProviders_MetadataProviderBase_MetadataRefreshComplete">MetadataRefreshComplete</a> event.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_OnMetadataRefreshException">OnMetadataRefreshException</a></td><td>
Raises the <a href="E_GSF_Historian_MetadataProviders_MetadataProviderBase_MetadataRefreshException">MetadataRefreshException</a> event.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_OnMetadataRefreshStart">OnMetadataRefreshStart</a></td><td>
Raises the <a href="E_GSF_Historian_MetadataProviders_MetadataProviderBase_MetadataRefreshStart">MetadataRefreshStart</a> event.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_OnMetadataRefreshTimeout">OnMetadataRefreshTimeout</a></td><td>
Raises the <a href="E_GSF_Historian_MetadataProviders_MetadataProviderBase_MetadataRefreshTimeout">MetadataRefreshTimeout</a> event.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnStatusUpdate">OnStatusUpdate</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_StatusUpdate">StatusUpdate</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_Refresh">Refresh</a></td><td>
Refreshes the <a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a> from an external source.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_MetadataProviders_RestWebServiceMetadataProvider_RefreshMetadata">RefreshMetadata</a></td><td>
Refreshes the <a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a> from a REST web service.
 (Overrides <a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_RefreshMetadata">MetadataProviderBase.RefreshMetadata()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_MetadataProviders_RestWebServiceMetadataProvider_SaveSettings">SaveSettings</a></td><td>
Saves RestWebServiceMetadataProvider settings to the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_SaveSettings">MetadataProviderBase.SaveSettings()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#restwebservicemetadataprovider-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_Adapter_Disposed">Disposed</a></td><td>
Occurs when <a href="T_GSF_Adapters_Adapter">Adapter</a> is disposed.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_Adapter_ExecutionException">ExecutionException</a></td><td>
Occurs when the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> encounters an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> during execution.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_MetadataProviders_MetadataProviderBase_MetadataRefreshComplete">MetadataRefreshComplete</a></td><td>
Occurs when <a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_Refresh">Refresh()</a> of <a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a> is completed.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_MetadataProviders_MetadataProviderBase_MetadataRefreshException">MetadataRefreshException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered during <a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_Refresh">Refresh()</a> of <a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a>.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_MetadataProviders_MetadataProviderBase_MetadataRefreshStart">MetadataRefreshStart</a></td><td>
Occurs when <a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_Refresh">Refresh()</a> of <a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a> is started.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_MetadataProviders_MetadataProviderBase_MetadataRefreshTimeout">MetadataRefreshTimeout</a></td><td>
Occurs when <a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_Refresh">Refresh()</a> of <a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a> times out.
 (Inherited from <a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_Adapter_StatusUpdate">StatusUpdate</a></td><td>
Occurs when the <a href="T_GSF_Adapters_Adapter">Adapter</a> wants to provide a status update.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr></table>&nbsp;
<a href="#restwebservicemetadataprovider-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#restwebservicemetadataprovider-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br /><a href="T_GSF_Historian_MetadataProviders_MetadataUpdater">GSF.Historian.MetadataProviders.MetadataUpdater</a><br />