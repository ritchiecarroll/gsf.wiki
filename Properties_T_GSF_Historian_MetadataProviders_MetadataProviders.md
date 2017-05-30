# MetadataProviders Properties
 

The <a href="T_GSF_Historian_MetadataProviders_MetadataProviders">MetadataProviders</a> type exposes the following members.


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
<a href="#metadataproviders-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Historian_MetadataProviders_MetadataProviders">MetadataProviders Class</a><br /><a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br />