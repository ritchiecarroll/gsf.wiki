# MetadataFile Class
 

Represents a file containing <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>s.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_IO_IsamDataFileBase_1">GSF.IO.IsamDataFileBase</a>(<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Historian.Files.MetadataFile<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(MetadataFile))]
public class MetadataFile : <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(GetType(MetadataFile))>
Public Class MetadataFile
	Inherits <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase</a>(Of <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(MetadataFile))]
public ref class MetadataFile : public <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>^>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(MetadataFile))>]
type MetadataFile =  
    class
        inherit <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.MetadataFile = function();

Type.createClass(
	'GSF.Historian.Files.MetadataFile',
	<a href="T_GSF_IO_IsamDataFileBase_1">GSF.IO.IsamDataFileBase`1</a>);
```

The MetadataFile type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_MetadataFile__ctor">MetadataFile</a></td><td>
Initializes a new instance of the MetadataFile class.</td></tr></table>&nbsp;
<a href="#metadatafile-class">Back to Top</a>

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
Determines legacy operation mode for the MetadataFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_IsamDataFileBase_1_LoadOnOpen">LoadOnOpen</a></td><td>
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
Gets the descriptive status of the MetadataFile.
 (Overrides <a href="P_GSF_IO_IsamDataFileBase_1_Status">IsamDataFileBase(T).Status</a>.)</td></tr></table>&nbsp;
<a href="#metadatafile-class">Back to Top</a>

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
<a href="#metadatafile-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_IsamDataFileBase_1_DataLoaded">DataLoaded</a></td><td>
Occurs when data has been read from disk into memory.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_IsamDataFileBase_1_DataLoading">DataLoading</a></td><td>
Occurs when data is being read from disk into memory.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_IsamDataFileBase_1_DataSaved">DataSaved</a></td><td>
Occurs when data has been saved from memory onto disk.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_IsamDataFileBase_1_DataSaving">DataSaving</a></td><td>
Occurs when data is being saved from memory onto disk.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_IsamDataFileBase_1_Disposed">Disposed</a></td><td>
Occurs when the class has been disposed.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_IsamDataFileBase_1_FileModified">FileModified</a></td><td>
Occurs when file data on the disk is modified.
 (Inherited from <a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a>.)</td></tr></table>&nbsp;
<a href="#metadatafile-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#metadatafile-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br /><a href="T_GSF_Historian_Files_MetadataRecord">GSF.Historian.Files.MetadataRecord</a><br />