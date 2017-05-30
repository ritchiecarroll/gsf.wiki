# MetadataFile Methods
 

The <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Close">Close</a></td><td>
Closes the file.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_MetadataFile_CreateNewRecord">CreateNewRecord</a></td><td>
Creates a new <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> with the specified *recordIndex*.
 (Overrides <a href="M_GSF_IO_IsamDataFileBase_1_CreateNewRecord">IsamDataFileBase(T).CreateNewRecord(Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Dispose">Dispose()</a></td><td>
Releases all the resources used by the file.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the file and optionally releases the managed resources.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the file is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_MetadataFile_GetRecordSize">GetRecordSize</a></td><td>
Gets the binary size of a <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.
 (Overrides <a href="M_GSF_IO_IsamDataFileBase_1_GetRecordSize">IsamDataFileBase(T).GetRecordSize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_Initialize">Initialize</a></td><td>
Initializes the file.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataFile_Load">Load</a></td><td>
Loads records from disk into memory.
 (Overrides <a href="M_GSF_IO_IsamDataFileBase_1_Load">IsamDataFileBase(T).Load()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataFile_LoadSettings">LoadSettings</a></td><td>
Loads saved settings of the file from the config file if the <a href="P_GSF_IO_IsamDataFileBase_1_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_IO_IsamDataFileBase_1_LoadSettings">IsamDataFileBase(T).LoadSettings()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_OnDataLoaded">OnDataLoaded</a></td><td>
Raises the <a href="E_GSF_IO_IsamDataFileBase_1_DataLoaded">DataLoaded</a> event.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_OnDataLoading">OnDataLoading</a></td><td>
Raises the <a href="E_GSF_IO_IsamDataFileBase_1_DataLoading">DataLoading</a> event.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_OnDataSaved">OnDataSaved</a></td><td>
Raises the <a href="E_GSF_IO_IsamDataFileBase_1_DataSaved">DataSaved</a> event.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_OnDataSaving">OnDataSaving</a></td><td>
Raises the <a href="E_GSF_IO_IsamDataFileBase_1_DataSaving">DataSaving</a> event.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_IsamDataFileBase_1_OnFileModified">OnFileModified</a></td><td>
Raises the <a href="E_GSF_IO_IsamDataFileBase_1_FileModified">FileModified</a> event.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataFile_Open">Open</a></td><td>
Opens the file.
 (Overrides <a href="M_GSF_IO_IsamDataFileBase_1_Open">IsamDataFileBase(T).Open()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataFile_Read">Read()</a></td><td>
Reads file records from disk if records were not loaded in memory otherwise returns the records in memory.
 (Overrides <a href="M_GSF_IO_IsamDataFileBase_1_Read">IsamDataFileBase(T).Read()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataFile_Read_1">Read(Int32)</a></td><td>
Reads specified file record from disk if records were not loaded in memory otherwise returns the record in memory.
 (Overrides <a href="M_GSF_IO_IsamDataFileBase_1_Read_1">IsamDataFileBase(T).Read(Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataFile_Read_2">Read(String)</a></td><td>
Reads <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>s that matches the *searchPattern*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataFile_Save">Save</a></td><td>
Saves records loaded in memory to disk.
 (Overrides <a href="M_GSF_IO_IsamDataFileBase_1_Save">IsamDataFileBase(T).Save()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataFile_SaveSettings">SaveSettings</a></td><td>
Saves settings of the file to the config file if the <a href="P_GSF_IO_IsamDataFileBase_1_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_IO_IsamDataFileBase_1_SaveSettings">IsamDataFileBase(T).SaveSettings()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataFile_Write">Write(IEnumerable(MetadataRecord))</a></td><td>
Writes specified records to disk if records were not loaded in memory otherwise updates the records in memory.
 (Overrides <a href="M_GSF_IO_IsamDataFileBase_1_Write">IsamDataFileBase(T).Write(IEnumerable(T))</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataFile_Write_1">Write(Int32, MetadataRecord)</a></td><td>
Writes specified record to disk if records were not loaded in memory otherwise updates the record in memory.
 (Overrides <a href="M_GSF_IO_IsamDataFileBase_1_Write_1">IsamDataFileBase(T).Write(Int32, T)</a>.)</td></tr></table>&nbsp;
<a href="#metadatafile-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#metadatafile-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />