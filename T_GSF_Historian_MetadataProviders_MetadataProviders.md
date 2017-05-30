# MetadataProviders Class
 

A class that loads all <a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">Metadata Provider</a> adapters.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Adapters_AdapterLoader_1">GSF.Adapters.AdapterLoader</a>(<a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Historian.MetadataProviders.MetadataProviders<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class MetadataProviders : <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader</a><<a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider</a>>
```

**VB**<br />
``` VB
Public Class MetadataProviders
	Inherits <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader</a>(Of <a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider</a>)
```

**C++**<br />
``` C++
public ref class MetadataProviders : public <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader</a><<a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider</a>^>
```

**F#**<br />
``` F#
type MetadataProviders =  
    class
        inherit <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader</a><<a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider</a>>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.MetadataProviders.MetadataProviders = function();

Type.createClass(
	'GSF.Historian.MetadataProviders.MetadataProviders',
	<a href="T_GSF_Adapters_AdapterLoader_1">GSF.Adapters.AdapterLoader`1</a>);
```

The MetadataProviders type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_MetadataProviders_MetadataProviders__ctor">MetadataProviders</a></td><td>
Initializes a new instance of the MetadataProviders class</td></tr></table>&nbsp;
<a href="#metadataproviders-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AdapterDirectory">AdapterDirectory</a></td><td>
Gets or sets the directory where <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> are located.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AdapterFileExtension">AdapterFileExtension</a></td><td>
Gets or sets the file extension of the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AdapterFileFormat">AdapterFileFormat</a></td><td>
Gets or sets the file format of the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a></td><td>
Gets a list of adapters loaded from the <a href="P_GSF_Adapters_AdapterLoader_1_AdapterDirectory">AdapterDirectory</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AdapterWatcher">AdapterWatcher</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/x7t1d0ky" target="_blank">FileSystemWatcher</a> object watching for new adapter assemblies added at runtime.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterMemoryUsage">AllowableAdapterMemoryUsage</a></td><td>
Gets or sets the memory in megabytes the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> are allowed to use before being flagged as offending by the internal monitoring process.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterProcessorUsage">AllowableAdapterProcessorUsage</a></td><td>
Gets or sets the processor time in % the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> are allowed to use before being flagged as offending by the internal monitoring process.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AllowableProcessMemoryUsage">AllowableProcessMemoryUsage</a></td><td>
Gets or sets the memory in megabytes the current process is allowed to use before the internal monitoring process starts looking for offending <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AllowableProcessProcessorUsage">AllowableProcessProcessorUsage</a></td><td>
Gets or sets the processor time in % the current process is allowed to use before the internal monitoring process starts looking for offending <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a> is currently enabled.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_IsolateAdapters">IsolateAdapters</a></td><td>
Gets or sets a boolean value that indicates whether <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> are loaded in separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> for isolated execution.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_MonitorAdapters">MonitorAdapters</a></td><td>
Gets or sets a boolean value that indicates whether resource utilization of <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> executing in <a href="P_GSF_Adapters_AdapterLoader_1_IsolateAdapters">isolation</a> is to be monitored.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_Name">Name</a></td><td>
Gets the unique identifier of the <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_OperationQueue">OperationQueue</a></td><td>
Gets the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> object to be used for queuing operations to be executed on <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a> settings are to be saved to the config file.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a> settings are to be saved to the config file if the <a href="P_GSF_Adapters_AdapterLoader_1_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_Status">Status</a></td><td>
Gets the descriptive status of the <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_WatchForAdapters">WatchForAdapters</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="P_GSF_Adapters_AdapterLoader_1_AdapterDirectory">AdapterDirectory</a> is to be monitored for new <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr></table>&nbsp;
<a href="#metadataproviders-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a> and optionally releases the managed resources.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_MetadataProviders_MetadataProviders_ExecuteAdapterOperation">ExecuteAdapterOperation</a></td><td>
Executes <a href="M_GSF_Historian_MetadataProviders_IMetadataProvider_Refresh">Refresh()</a> on the specified metadata provider *adapter*.
 (Overrides <a href="M_GSF_Adapters_AdapterLoader_1_ExecuteAdapterOperation">AdapterLoader(T).ExecuteAdapterOperation(T, Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a> is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_GetMemoryUsage">GetMemoryUsage</a></td><td>
Gets the memory usage in bytes of the specified *process*.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_GetProcessorUsage">GetProcessorUsage</a></td><td>
Gets the % processor usage of the specified *process*.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_Initialize">Initialize()</a></td><td>
Initializes the <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_Initialize_1">Initialize(IEnumerable(Type))</a></td><td>
Initializes the <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_LoadSettings">LoadSettings</a></td><td>
Loads saved <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a> settings from the config file if the <a href="P_GSF_Adapters_AdapterLoader_1_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_MonitorAdapterResources">MonitorAdapterResources</a></td><td>
Monitors the resource utilization of <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_OnAdapterCreated">OnAdapterCreated</a></td><td>
Raises the <a href="E_GSF_Adapters_AdapterLoader_1_AdapterCreated">AdapterCreated</a> event.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_OnAdapterLoaded">OnAdapterLoaded</a></td><td>
Raises the <a href="E_GSF_Adapters_AdapterLoader_1_AdapterLoaded">AdapterLoaded</a> event.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_OnAdapterLoadException">OnAdapterLoadException</a></td><td>
Raises the <a href="E_GSF_Adapters_AdapterLoader_1_AdapterLoadException">AdapterLoadException</a> event.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_OnAdapterResourceUsageExceeded">OnAdapterResourceUsageExceeded</a></td><td>
Raises the <a href="E_GSF_Adapters_AdapterLoader_1_AdapterResourceUsageExceeded">AdapterResourceUsageExceeded</a> event.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_OnAdapterUnloaded">OnAdapterUnloaded</a></td><td>
Raises the <a href="E_GSF_Adapters_AdapterLoader_1_AdapterUnloaded">AdapterUnloaded</a> event.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_OnOperationExecutionException">OnOperationExecutionException</a></td><td>
Raises the <a href="E_GSF_Adapters_AdapterLoader_1_OperationExecutionException">OperationExecutionException</a> event.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_ProcessAdapter">ProcessAdapter(String)</a></td><td>
Processes the *adapterFile* by deserializing it.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_ProcessAdapter_1">ProcessAdapter(Type)</a></td><td>
Processes the *adapterType* by instantiating it.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_MetadataProviders_MetadataProviders_RefreshAll">RefreshAll</a></td><td><a href="M_GSF_Historian_MetadataProviders_IMetadataProvider_Refresh">Refresh()</a>es the <a href="P_GSF_Historian_MetadataProviders_IMetadataProvider_Metadata">Metadata</a> using all loaded metadata provider <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_MetadataProviders_MetadataProviders_RefreshOne">RefreshOne</a></td><td><a href="M_GSF_Historian_MetadataProviders_IMetadataProvider_Refresh">Refresh()</a>es the <a href="P_GSF_Historian_MetadataProviders_IMetadataProvider_Metadata">Metadata</a> using the specified *provider* from the loaded metadata provider <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_SaveSettings">SaveSettings</a></td><td>
Saves <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a> settings to the config file if the <a href="P_GSF_Adapters_AdapterLoader_1_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#metadataproviders-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_AdapterCreated">AdapterCreated</a></td><td>
Occurs when a new adapter is found and instantiated.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_AdapterLoaded">AdapterLoaded</a></td><td>
Occurs when a new adapter is loaded to the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> list.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_AdapterLoadException">AdapterLoadException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when loading an adapter.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_AdapterResourceUsageExceeded">AdapterResourceUsageExceeded</a></td><td>
Occurs when an adapter has exceeded either the <a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterMemoryUsage">AllowableAdapterMemoryUsage</a> or <a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterProcessorUsage">AllowableAdapterProcessorUsage</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_AdapterUnloaded">AdapterUnloaded</a></td><td>
Occurs when an existing adapter is unloaded from the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> list.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_Disposed">Disposed</a></td><td>
Occurs when the class has been disposed.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_OperationExecutionException">OperationExecutionException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while executing a queued operation on one the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.
 (Inherited from <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.)</td></tr></table>&nbsp;
<a href="#metadataproviders-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#metadataproviders-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br /><a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">GSF.Historian.MetadataProviders.IMetadataProvider</a><br />