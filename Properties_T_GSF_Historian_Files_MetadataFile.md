# MetadataFile Properties
 

The <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_AutoSaveInterval">AutoSaveInterval</a></td><td>
Gets or sets the interval in milliseconds at which the records loaded in memory are to be persisted to disk.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the file is currently enabled.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_FileAccessMode">FileAccessMode</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a> value to use when opening the file.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_FileData">FileData</a></td><td>
Gets the underlying <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> of the file.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_FileDataLock">FileDataLock</a></td><td>
Gets the locking object for the <a href="P_GSF_IO_IsamDataFileBase_1_FileData">FileData</a> stream.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataFile_FileName">FileName</a></td><td>
Gets or sets the name of the file.
 (Overrides <a href="P_GSF_IO_IsamDataFileBase_1_FileName">IsamDataFileBase(T).FileName</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataFile_IsCorrupt">IsCorrupt</a></td><td>
Gets a boolean value that indicates whether the file data on disk is corrupt.
 (Overrides <a href="P_GSF_IO_IsamDataFileBase_1_IsCorrupt">IsamDataFileBase(T).IsCorrupt</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_IsOpen">IsOpen</a></td><td>
Gets a boolean value that indicates whether the file is open.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataFile_LegacyMode">LegacyMode</a></td><td>
Determines legacy operation mode for the <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_LoadOnOpen">LoadOnOpen</a></td><td>
Gets or sets a boolean value that indicates whether records are to be loaded automatically in memory when the file is opened.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_LoadWaitHandle">LoadWaitHandle</a></td><td>
Gets wait handle for loading data.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_MemoryUsage">MemoryUsage</a></td><td>
Gets the approximate memory consumption (in KB) of the file.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_Name">Name</a></td><td>
Gets the unique identifier of the file.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether the file settings are to be saved to the config file.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataFile_RecordsInMemory">RecordsInMemory</a></td><td>
Gets the number of file records loaded in memory.
 (Overrides <a href="P_GSF_IO_IsamDataFileBase_1_RecordsInMemory">IsamDataFileBase(T).RecordsInMemory</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataFile_RecordsOnDisk">RecordsOnDisk</a></td><td>
Gets the number of file records on the disk.
 (Overrides <a href="P_GSF_IO_IsamDataFileBase_1_RecordsOnDisk">IsamDataFileBase(T).RecordsOnDisk</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_ReloadOnModify">ReloadOnModify</a></td><td>
Gets or sets a boolean value that indicates whether records loaded in memory are to be re-loaded when the file is modified on disk.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_SaveOnClose">SaveOnClose</a></td><td>
Gets or sets a boolean value that indicates whether records loaded in memory are to be persisted to disk when the file is closed.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_SaveWaitHandle">SaveWaitHandle</a></td><td>
Gets wait handle for saving data.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which the file settings are to be saved to the config file if the <a href="P_GSF_IO_IsamDataFileBase_1_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_MetadataFile_Status">Status</a></td><td>
Gets the descriptive status of the <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>.
 (Overrides <a href="P_GSF_IO_IsamDataFileBase_1_Status">IsamDataFileBase(T).Status</a>.)</td></tr></table>&nbsp;
<a href="#metadatafile-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />