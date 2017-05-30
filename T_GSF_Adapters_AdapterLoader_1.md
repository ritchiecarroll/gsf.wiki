# AdapterLoader(*T*) Class
 

Represents a generic loader of adapters.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Adapters.AdapterLoader(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_DataServices_DataServices">GSF.Historian.DataServices.DataServices</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_MetadataProviders_MetadataProviders">GSF.Historian.MetadataProviders.MetadataProviders</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Notifiers_Notifiers">GSF.Historian.Notifiers.Notifiers</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Replication_ReplicationProviders">GSF.Historian.Replication.ReplicationProviders</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ServiceProcess_ServiceMonitors">GSF.ServiceProcess.ServiceMonitors</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class AdapterLoader<T> : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
where T : class, <a href="T_GSF_Adapters_IAdapter">IAdapter</a>

```

**VB**<br />
``` VB
Public Class AdapterLoader(Of T As {Class, <a href="T_GSF_Adapters_IAdapter">IAdapter</a>})
	Implements <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
generic<typename T>
where T : ref class, <a href="T_GSF_Adapters_IAdapter">IAdapter</a>
public ref class AdapterLoader : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
type AdapterLoader<'T when 'T : not struct and <a href="T_GSF_Adapters_IAdapter">IAdapter</a>> =  
    class
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of adapters to be loaded.</dd></dl>&nbsp;
The AdapterLoader(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1__ctor">AdapterLoader(T)</a></td><td>
Initializes a new instance of the AdapterLoader(T) class.</td></tr></table>&nbsp;
<a href="#adapterloader(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AdapterDirectory">AdapterDirectory</a></td><td>
Gets or sets the directory where <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> are located.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AdapterFileExtension">AdapterFileExtension</a></td><td>
Gets or sets the file extension of the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AdapterFileFormat">AdapterFileFormat</a></td><td>
Gets or sets the file format of the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a></td><td>
Gets a list of adapters loaded from the <a href="P_GSF_Adapters_AdapterLoader_1_AdapterDirectory">AdapterDirectory</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AdapterWatcher">AdapterWatcher</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/x7t1d0ky" target="_blank">FileSystemWatcher</a> object watching for new adapter assemblies added at runtime.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterMemoryUsage">AllowableAdapterMemoryUsage</a></td><td>
Gets or sets the memory in megabytes the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> are allowed to use before being flagged as offending by the internal monitoring process.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterProcessorUsage">AllowableAdapterProcessorUsage</a></td><td>
Gets or sets the processor time in % the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> are allowed to use before being flagged as offending by the internal monitoring process.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AllowableProcessMemoryUsage">AllowableProcessMemoryUsage</a></td><td>
Gets or sets the memory in megabytes the current process is allowed to use before the internal monitoring process starts looking for offending <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_AllowableProcessProcessorUsage">AllowableProcessProcessorUsage</a></td><td>
Gets or sets the processor time in % the current process is allowed to use before the internal monitoring process starts looking for offending <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the AdapterLoader(T) is currently enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_IsolateAdapters">IsolateAdapters</a></td><td>
Gets or sets a boolean value that indicates whether <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> are loaded in separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> for isolated execution.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_MonitorAdapters">MonitorAdapters</a></td><td>
Gets or sets a boolean value that indicates whether resource utilization of <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> executing in <a href="P_GSF_Adapters_AdapterLoader_1_IsolateAdapters">isolation</a> is to be monitored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_Name">Name</a></td><td>
Gets the unique identifier of the AdapterLoader(T).</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_OperationQueue">OperationQueue</a></td><td>
Gets the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> object to be used for queuing operations to be executed on <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether AdapterLoader(T) settings are to be saved to the config file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which AdapterLoader(T) settings are to be saved to the config file if the <a href="P_GSF_Adapters_AdapterLoader_1_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_Status">Status</a></td><td>
Gets the descriptive status of the AdapterLoader(T).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_AdapterLoader_1_WatchForAdapters">WatchForAdapters</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="P_GSF_Adapters_AdapterLoader_1_AdapterDirectory">AdapterDirectory</a> is to be monitored for new <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.</td></tr></table>&nbsp;
<a href="#adapterloader(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_Dispose">Dispose()</a></td><td>
Releases all the resources used by the AdapterLoader(T).</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the AdapterLoader(T) and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_ExecuteAdapterOperation">ExecuteAdapterOperation</a></td><td>
Executes an operation on the *adapter* with the given *data*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the AdapterLoader(T) is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_GetMemoryUsage">GetMemoryUsage</a></td><td>
Gets the memory usage in bytes of the specified *process*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_GetProcessorUsage">GetProcessorUsage</a></td><td>
Gets the % processor usage of the specified *process*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_Initialize">Initialize()</a></td><td>
Initializes the AdapterLoader(T).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_Initialize_1">Initialize(IEnumerable(Type))</a></td><td>
Initializes the AdapterLoader(T).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_LoadSettings">LoadSettings</a></td><td>
Loads saved AdapterLoader(T) settings from the config file if the <a href="P_GSF_Adapters_AdapterLoader_1_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_MonitorAdapterResources">MonitorAdapterResources</a></td><td>
Monitors the resource utilization of <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_OnAdapterCreated">OnAdapterCreated</a></td><td>
Raises the <a href="E_GSF_Adapters_AdapterLoader_1_AdapterCreated">AdapterCreated</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_OnAdapterLoaded">OnAdapterLoaded</a></td><td>
Raises the <a href="E_GSF_Adapters_AdapterLoader_1_AdapterLoaded">AdapterLoaded</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_OnAdapterLoadException">OnAdapterLoadException</a></td><td>
Raises the <a href="E_GSF_Adapters_AdapterLoader_1_AdapterLoadException">AdapterLoadException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_OnAdapterResourceUsageExceeded">OnAdapterResourceUsageExceeded</a></td><td>
Raises the <a href="E_GSF_Adapters_AdapterLoader_1_AdapterResourceUsageExceeded">AdapterResourceUsageExceeded</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_OnAdapterUnloaded">OnAdapterUnloaded</a></td><td>
Raises the <a href="E_GSF_Adapters_AdapterLoader_1_AdapterUnloaded">AdapterUnloaded</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_OnOperationExecutionException">OnOperationExecutionException</a></td><td>
Raises the <a href="E_GSF_Adapters_AdapterLoader_1_OperationExecutionException">OperationExecutionException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_ProcessAdapter">ProcessAdapter(String)</a></td><td>
Processes the *adapterFile* by deserializing it.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_ProcessAdapter_1">ProcessAdapter(Type)</a></td><td>
Processes the *adapterType* by instantiating it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_AdapterLoader_1_SaveSettings">SaveSettings</a></td><td>
Saves AdapterLoader(T) settings to the config file if the <a href="P_GSF_Adapters_AdapterLoader_1_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#adapterloader(*t*)-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_AdapterCreated">AdapterCreated</a></td><td>
Occurs when a new adapter is found and instantiated.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_AdapterLoaded">AdapterLoaded</a></td><td>
Occurs when a new adapter is loaded to the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> list.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_AdapterLoadException">AdapterLoadException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when loading an adapter.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_AdapterResourceUsageExceeded">AdapterResourceUsageExceeded</a></td><td>
Occurs when an adapter has exceeded either the <a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterMemoryUsage">AllowableAdapterMemoryUsage</a> or <a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterProcessorUsage">AllowableAdapterProcessorUsage</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_AdapterUnloaded">AdapterUnloaded</a></td><td>
Occurs when an existing adapter is unloaded from the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> list.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_Disposed">Disposed</a></td><td>
Occurs when the class has been disposed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_AdapterLoader_1_OperationExecutionException">OperationExecutionException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while executing a queued operation on one the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.</td></tr></table>&nbsp;
<a href="#adapterloader(*t*)-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Adapters_AdapterLoader_1_DefaultAdapterDirectory">DefaultAdapterDirectory</a></td><td>
Specifies the default value for the <a href="P_GSF_Adapters_AdapterLoader_1_AdapterDirectory">AdapterDirectory</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Adapters_AdapterLoader_1_DefaultAdapterFileExtension">DefaultAdapterFileExtension</a></td><td>
Specifies the default value for the <a href="P_GSF_Adapters_AdapterLoader_1_AdapterFileExtension">AdapterFileExtension</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Adapters_AdapterLoader_1_DefaultAdapterFileFormat">DefaultAdapterFileFormat</a></td><td>
Specifies the default value for the <a href="P_GSF_Adapters_AdapterLoader_1_AdapterFileFormat">AdapterFileFormat</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Adapters_AdapterLoader_1_DefaultAllowableAdapterMemoryUsage">DefaultAllowableAdapterMemoryUsage</a></td><td>
Specifies the default value for the <a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterMemoryUsage">AllowableAdapterMemoryUsage</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Adapters_AdapterLoader_1_DefaultAllowableAdapterProcessorUsage">DefaultAllowableAdapterProcessorUsage</a></td><td>
Specifies the default value for the <a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterProcessorUsage">AllowableAdapterProcessorUsage</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Adapters_AdapterLoader_1_DefaultAllowableProcessMemoryUsage">DefaultAllowableProcessMemoryUsage</a></td><td>
Specifies the default value for the <a href="P_GSF_Adapters_AdapterLoader_1_AllowableProcessMemoryUsage">AllowableProcessMemoryUsage</a> property</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Adapters_AdapterLoader_1_DefaultAllowableProcessProcessorUsage">DefaultAllowableProcessProcessorUsage</a></td><td>
Specifies the default value for the <a href="P_GSF_Adapters_AdapterLoader_1_AllowableProcessProcessorUsage">AllowableProcessProcessorUsage</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Adapters_AdapterLoader_1_DefaultIsolateAdapters">DefaultIsolateAdapters</a></td><td>
Specifies the default value for the <a href="P_GSF_Adapters_AdapterLoader_1_IsolateAdapters">IsolateAdapters</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Adapters_AdapterLoader_1_DefaultMonitorAdapters">DefaultMonitorAdapters</a></td><td>
Specifies the default value for the <a href="P_GSF_Adapters_AdapterLoader_1_MonitorAdapters">MonitorAdapters</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Adapters_AdapterLoader_1_DefaultWatchForAdapters">DefaultWatchForAdapters</a></td><td>
Specifies the default value for the <a href="P_GSF_Adapters_AdapterLoader_1_WatchForAdapters">WatchForAdapters</a> property.</td></tr></table>&nbsp;
<a href="#adapterloader(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#adapterloader(*t*)-class">Back to Top</a>

## Examples
This example show how to use the AdapterLoader(T) to isolate adapters in separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a>s and monitor their resource usage: 
```
using System;
using System.Collections.Generic;
using System.Text;
using System.Threading;
using GSF;
using GSF.Adapters;
using GSF.Security.Cryptography;

class Program
{
    static AdapterLoader<PublishAdapterBase> s_adapterLoader;

    static void Main(string[] args)
    {
        // Enable app domain resource monitoring.
        AppDomain.MonitoringIsEnabled = true;

        // Load adapters that mimic data publishing.
        s_adapterLoader = new AdapterLoader<PublishAdapterBase>();
        s_adapterLoader.IsolateAdapters = true;
        s_adapterLoader.MonitorAdapters = true;
        s_adapterLoader.AdapterFileExtension = "*.exe";
        s_adapterLoader.AllowableProcessMemoryUsage = 200;
        s_adapterLoader.AllowableProcessProcessorUsage = 50;
        s_adapterLoader.AllowableAdapterMemoryUsage = 100;
        s_adapterLoader.AllowableAdapterProcessorUsage = 25;
        s_adapterLoader.AdapterLoaded += OnAdapterLoaded;
        s_adapterLoader.AdapterUnloaded += OnAdapterUnloaded;
        s_adapterLoader.AdapterResourceUsageExceeded += OnAdapterResourceUsageExceeded;
        s_adapterLoader.Initialize();

        // Shutdown.
        Console.ReadLine();
        s_adapterLoader.Dispose();
    }

    static void OnAdapterLoaded(object sender, EventArgs<PublishAdapterBase> e)
    {
        Console.WriteLine("{0} has been loaded\r\n", e.Argument.GetType().Name);
    }

    static void OnAdapterUnloaded(object sender, EventArgs<PublishAdapterBase> e)
    {
        Console.WriteLine("{0} has been unloaded\r\n", e.Argument.GetType().Name);
    }

    static void OnAdapterResourceUsageExceeded(object sender, GSF.EventArgs<PublishAdapterBase> e)
    {
        Console.WriteLine("{0} status:", e.Argument.Name);
        Console.WriteLine(e.Argument.Status);

        // Remove the adapter in order to reclaim the resources used by it.
        lock (s_adapterLoader.Adapters)
        {
            s_adapterLoader.Adapters.Remove(e.Argument);
        }
    }
}

/// <summary>
/// Base adapter class.
/// </summary>
public abstract class PublishAdapterBase : Adapter
{
    public PublishAdapterBase()
    {
        Data = new List<byte[]>();
    }

    public List<byte[]> Data { get; set; }

    public override void Initialize()
    {
        base.Initialize();
        new Thread(Publish).Start();
    }

    protected abstract void Publish();
}

/// <summary>
/// Adapter that does not manage memory well.
/// </summary>
public class PublishAdapterA : PublishAdapterBase
{
    protected override void Publish()
    {
        while (true)
        {
            for (int i = 0; i < 10000; i++)
            {
                Data.Add(new byte[10]);
            }
            Thread.Sleep(100);
        }
    }
}

/// <summary>
/// Adapter that uses the processor in excess.
/// </summary>
public class PublishAdapterB : PublishAdapterBase
{
    protected override void Publish()
    {
        string text = string.Empty;
        System.Random random = new System.Random();
        while (true)
        {
            for (int i = 0; i < 10; i++)
            {
                for (int j = 0; j < 4; j++)
                {
                    text += (char)random.Next(256);
                }
                Data.Add(Encoding.ASCII.GetBytes(text.Encrypt("C1pH3r", CipherStrength.Aes256)).BlockCopy(0, 1));
            }
            Thread.Sleep(10);
        }
    }
}
```


## See Also


#### Reference
<a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br /><a href="T_GSF_Adapters_Adapter">GSF.Adapters.Adapter</a><br /><a href="T_GSF_Adapters_IAdapter">GSF.Adapters.IAdapter</a><br />