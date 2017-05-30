# ArchiveFile Class
 

Represents a file that contains <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Historian.Files.ArchiveFile<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(ArchiveFile))]
public class ArchiveFile : <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, 
	<a href="T_GSF_Historian_IArchive">IArchive</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(GetType(ArchiveFile))>
Public Class ArchiveFile
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>
	Implements <a href="T_GSF_Historian_IArchive">IArchive</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(ArchiveFile))]
public ref class ArchiveFile : public <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, 
	<a href="T_GSF_Historian_IArchive">IArchive</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(ArchiveFile))>]
type ArchiveFile =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>
        interface <a href="T_GSF_Historian_IArchive">IArchive</a>
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.ArchiveFile = function();

Type.createClass(
	'GSF.Historian.Files.ArchiveFile',
	<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>,
	<a href="T_GSF_Historian_IArchive">GSF.Historian.IArchive</a>,
	<a href="T_GSF_ISupportLifecycle">GSF.ISupportLifecycle</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/sk9ex42t" target="_blank">ISupportInitialize</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>,
	<a href="T_GSF_Configuration_IPersistSettings">GSF.Configuration.IPersistSettings</a>);
```

The ArchiveFile type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile__ctor">ArchiveFile()</a></td><td>
Initializes a new instance of the ArchiveFile class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile__ctor_1">ArchiveFile(IContainer)</a></td><td>
Initializes a new instance of the ArchiveFile class.</td></tr></table>&nbsp;
<a href="#archivefile-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_ArchiveOffloadCount">ArchiveOffloadCount</a></td><td>
Gets or sets the number of historic ArchiveFiles to be offloaded to the <a href="P_GSF_Historian_Files_ArchiveFile_ArchiveOffloadLocation">ArchiveOffloadLocation</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_ArchiveOffloadLocation">ArchiveOffloadLocation</a></td><td>
Gets or sets the path to the directory where historic ArchiveFiles are to be offloaded to make space in the primary archive location. Set to *DELETE* to remove historic files instead of moving them to an offload location.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_ArchiveOffloadMaxAge">ArchiveOffloadMaxAge</a></td><td>
Gets or sets the maximum number of days before an archive file triggers the offload of historic ArchiveFiles.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_ArchiveOffloadThreshold">ArchiveOffloadThreshold</a></td><td>
Gets or sets the free disk space (in %) of the primary archive location that triggers the offload of historic ArchiveFiles.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_CacheWrites">CacheWrites</a></td><td>
Gets or sets a boolean value that indicates whether writes to the disk are to be cached for performance efficiency.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_CompressData">CompressData</a></td><td>
Gets or set a boolean value that indicates whether incoming <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s are to be compressed to save space.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_ConserveMemory">ConserveMemory</a></td><td>
Gets or sets a boolean value that indicates whether memory usage is to be kept low for performance efficiency.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_CurrentWriteStatistics">CurrentWriteStatistics</a></td><td>
Gets the <a href="T_GSF_Collections_ProcessQueueStatistics">ProcessQueueStatistics</a> for the internal current data write <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_DataBlockSize">DataBlockSize</a></td><td>
Gets or sets the size (in KB) of the <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_DiscardOutOfSequenceData">DiscardOutOfSequenceData</a></td><td>
Gets or sets a boolean value that indicates whether incoming <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s with out-of-sequence <a href="T_GSF_Historian_TimeTag">TimeTag</a> are to be discarded.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the ArchiveFile is currently enabled.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_Fat">Fat</a></td><td>
Gets the <a href="T_GSF_Historian_Files_ArchiveFileAllocationTable">ArchiveFileAllocationTable</a> of the ArchiveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_FileAccessMode">FileAccessMode</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/4z36sx0f" target="_blank">FileAccess</a> value to use when opening the ArchiveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_FileData">FileData</a></td><td>
Gets the underlying <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> of the ArchiveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_FileName">FileName</a></td><td>
Gets or sets the name of the ArchiveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_FileSize">FileSize</a></td><td>
Gets or sets the size (in MB) of the ArchiveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_FileType">FileType</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Files_ArchiveFileType">ArchiveFileType</a> of the ArchiveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_HistoricWriteStatistics">HistoricWriteStatistics</a></td><td>
Gets the <a href="T_GSF_Collections_ProcessQueueStatistics">ProcessQueueStatistics</a> for the internal historic data write <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_IntercomFile">IntercomFile</a></td><td>
Gets or sets the <a href="P_GSF_Historian_Files_ArchiveFile_IntercomFile">IntercomFile</a> used by the ArchiveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_IsOpen">IsOpen</a></td><td>
Gets a boolean value that indicates whether the ArchiveFile is currently open.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_LeadTimeTolerance">LeadTimeTolerance</a></td><td>
Gets or sets the number of minutes by which incoming <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a> can be ahead of local system clock and still be considered valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_MaxHistoricArchiveFiles">MaxHistoricArchiveFiles</a></td><td>
Gets or sets the maximum number of historic ArchiveFiles to be kept at both the primary and offload locations combined.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_MetadataFile">MetadataFile</a></td><td>
Gets or sets the <a href="P_GSF_Historian_Files_ArchiveFile_MetadataFile">MetadataFile</a> used by the ArchiveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_MonitorNewArchiveFiles">MonitorNewArchiveFiles</a></td><td>
Gets or sets a boolean value that indicates whether to monitor and load newly encountered archive files.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_Name">Name</a></td><td>
Gets the unique identifier of the ArchiveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_OutOfSequenceWriteStatistics">OutOfSequenceWriteStatistics</a></td><td>
Gets the <a href="T_GSF_Collections_ProcessQueueStatistics">ProcessQueueStatistics</a> for the internal out-of-sequence data write <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether the settings of ArchiveFile are to be saved to the config file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_RolloverPreparationThreshold">RolloverPreparationThreshold</a></td><td>
Gets or sets the ArchiveFile usage (in %) that will trigger the creation of an empty ArchiveFile for rollover.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_RolloverWaitHandle">RolloverWaitHandle</a></td><td>
Gets wait handle used to synchronize roll-over access.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which the settings of ArchiveFile are to be saved to the config file if the <a href="P_GSF_Historian_Files_ArchiveFile_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_StateFile">StateFile</a></td><td>
Gets or sets the <a href="P_GSF_Historian_Files_ArchiveFile_StateFile">StateFile</a> used by the ArchiveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_Statistics">Statistics</a></td><td>
Gets the <a href="T_GSF_Historian_Files_ArchiveFileStatistics">ArchiveFileStatistics</a> object of the ArchiveFile.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFile_Status">Status</a></td><td>
Gets the descriptive status of the ArchiveFile.</td></tr></table>&nbsp;
<a href="#archivefile-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_BeginInit">BeginInit</a></td><td>
Performs necessary operations before the ArchiveFile properties are initialized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_Close">Close</a></td><td>
Closes the ArchiveFile if it <a href="P_GSF_Historian_Files_ArchiveFile_IsOpen">IsOpen</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the ArchiveFile and optionally releases the managed resources.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/d9yzd5cx" target="_blank">Component.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_EndInit">EndInit</a></td><td>
Performs necessary operations after the ArchiveFile properties are initialized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/az5741fh" target="_blank">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6szz9afc" target="_blank">GetService</a></td><td>
Returns an object that represents a service provided by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> or by its <a href="http://msdn2.microsoft.com/en-us/library/bxa2xz9d" target="_blank">Container</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_Initialize">Initialize</a></td><td>
Initializes the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_LoadSettings">LoadSettings</a></td><td>
Loads saved settings for the ArchiveFile from the config file if the <a href="P_GSF_Historian_Files_ArchiveFile_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_MaximumDataBlocks">MaximumDataBlocks</a></td><td>
Returns the number of <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s an ArchiveFile can have.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnDataReadException">OnDataReadException</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_DataReadException">DataReadException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnDataWriteException">OnDataWriteException</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_DataWriteException">DataWriteException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnFileFull">OnFileFull</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_FileFull">FileFull</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnFutureDataReceived">OnFutureDataReceived</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_FutureDataReceived">FutureDataReceived</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnHistoricDataReceived">OnHistoricDataReceived</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_HistoricDataReceived">HistoricDataReceived</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnHistoricFileListBuildComplete">OnHistoricFileListBuildComplete</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_HistoricFileListBuildComplete">HistoricFileListBuildComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnHistoricFileListBuildException">OnHistoricFileListBuildException</a></td><td>
Raise the <a href="E_GSF_Historian_Files_ArchiveFile_HistoricFileListBuildException">HistoricFileListBuildException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnHistoricFileListBuildStart">OnHistoricFileListBuildStart</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_HistoricFileListBuildStart">HistoricFileListBuildStart</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnHistoricFileListUpdated">OnHistoricFileListUpdated</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_HistoricFileListUpdated">HistoricFileListUpdated</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnMetadataUpdated">OnMetadataUpdated</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_MetadataUpdated">MetadataUpdated</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnOffloadComplete">OnOffloadComplete</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_OffloadComplete">OffloadComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnOffloadException">OnOffloadException</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_OffloadException">OffloadException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnOffloadProgress">OnOffloadProgress</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_OffloadProgress">OffloadProgress</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnOffloadStart">OnOffloadStart</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_OffloadStart">OffloadStart</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnOrphanDataReceived">OnOrphanDataReceived</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_OrphanDataReceived">OrphanDataReceived</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnOutOfSequenceDataReceived">OnOutOfSequenceDataReceived</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_OutOfSequenceDataReceived">OutOfSequenceDataReceived</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnProcessAlarmNotification">OnProcessAlarmNotification</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_ProcessAlarmNotification">ProcessAlarmNotification</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnRolloverComplete">OnRolloverComplete</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_RolloverComplete">RolloverComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnRolloverException">OnRolloverException</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_RolloverException">RolloverException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnRolloverPreparationComplete">OnRolloverPreparationComplete</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_RolloverPreparationComplete">RolloverPreparationComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnRolloverPreparationException">OnRolloverPreparationException</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_RolloverPreparationException">RolloverPreparationException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnRolloverPreparationStart">OnRolloverPreparationStart</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_RolloverPreparationStart">RolloverPreparationStart</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_OnRolloverStart">OnRolloverStart</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveFile_RolloverStart">RolloverStart</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_Open">Open</a></td><td>
Opens the ArchiveFile for use.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData_2">ReadData(IEnumerable(Int32), Boolean)</a></td><td>
Reads all <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile for the specified *historianIDs*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData_9">ReadData(Int32, Boolean)</a></td><td>
Reads all <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData_1">ReadData(IEnumerable(Int32), TimeTag, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData_3">ReadData(IEnumerable(Int32), DateTime, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData_5">ReadData(IEnumerable(Int32), String, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData_8">ReadData(Int32, TimeTag, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData_10">ReadData(Int32, DateTime, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData_12">ReadData(Int32, String, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData">ReadData(IEnumerable(Int32), TimeTag, TimeTag, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData_4">ReadData(IEnumerable(Int32), DateTime, DateTime, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData_6">ReadData(IEnumerable(Int32), String, String, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData_7">ReadData(Int32, TimeTag, TimeTag, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData_11">ReadData(Int32, DateTime, DateTime, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadData_13">ReadData(Int32, String, String, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadMetaData">ReadMetaData</a></td><td>
Reads <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadMetaDataSummary">ReadMetaDataSummary</a></td><td>
Reads <a href="T_GSF_Historian_Files_MetadataRecordSummary">MetadataRecordSummary</a> for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadStateData">ReadStateData</a></td><td>
Reads <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_ReadStateDataSummary">ReadStateDataSummary</a></td><td>
Reads <a href="T_GSF_Historian_Files_StateRecordSummary">StateRecordSummary</a> for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_Rollover">Rollover</a></td><td>
Performs rollover of active ArchiveFile to a new ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_Save">Save</a></td><td>
Saves the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_SaveSettings">SaveSettings</a></td><td>
Saves settings for the ArchiveFile to the config file if the <a href="P_GSF_Historian_Files_ArchiveFile_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_SynchronizeStateFile">SynchronizeStateFile</a></td><td>
Requests a resynchronization of the state file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_WaitForReadersRelease">WaitForReadersRelease</a></td><td>
Waits for all readers to relinquish read locks on active file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_WriteData">WriteData(IDataPoint)</a></td><td>
Writes the specified *dataPoint* to the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_WriteData_1">WriteData(IEnumerable(IDataPoint))</a></td><td>
Writes the specified *dataPoints* to the ArchiveFile.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_WriteMetaData">WriteMetaData</a></td><td>
Writes *metadata* for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFile_WriteStateData">WriteStateData</a></td><td>
Writes *statedata* for the specified *historianID*.</td></tr></table>&nbsp;
<a href="#archivefile-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_DataReadException">DataReadException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while reading <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> from the current or historic ArchiveFile.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_DataWriteException">DataWriteException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while writing <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> to the current or historic ArchiveFile.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_FileFull">FileFull</a></td><td>
Occurs when the active ArchiveFile if full.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_FutureDataReceived">FutureDataReceived</a></td><td>
Occurs when <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> is received with <a href="T_GSF_Historian_TimeTag">TimeTag</a> ahead of the local clock by more than the <a href="P_GSF_Historian_Files_ArchiveFile_LeadTimeTolerance">LeadTimeTolerance</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_HistoricDataReceived">HistoricDataReceived</a></td><td>
Occurs when <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> that belongs to a historic ArchiveFile is received for archival.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_HistoricFileListBuildComplete">HistoricFileListBuildComplete</a></td><td>
Occurs when the process of building historic ArchiveFile list is complete.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_HistoricFileListBuildException">HistoricFileListBuildException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered in historic ArchiveFile list building process.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_HistoricFileListBuildStart">HistoricFileListBuildStart</a></td><td>
Occurs when the process of building historic ArchiveFile list is started.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_HistoricFileListUpdated">HistoricFileListUpdated</a></td><td>
Occurs when the historic ArchiveFile list is updated to reflect addition or deletion of historic ArchiveFiles.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_MetadataUpdated">MetadataUpdated</a></td><td>
Occurs when associated Metadata file is updated.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_OffloadComplete">OffloadComplete</a></td><td>
Occurs when the process of offloading historic ArchiveFiles is complete.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_OffloadException">OffloadException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered during the historic ArchiveFile offload process.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_OffloadProgress">OffloadProgress</a></td><td>
Occurs when an historic ArchiveFile is being offloaded.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_OffloadStart">OffloadStart</a></td><td>
Occurs when the process of offloading historic ArchiveFiles is started.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_OrphanDataReceived">OrphanDataReceived</a></td><td>
Occurs when <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> is received for which a <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> or <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> does not exist or is marked as disabled.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_OutOfSequenceDataReceived">OutOfSequenceDataReceived</a></td><td>
Occurs when misaligned (by time) <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> is received for archival.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_ProcessAlarmNotification">ProcessAlarmNotification</a></td><td>
Occurs when <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> triggers an alarm notification.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_RolloverComplete">RolloverComplete</a></td><td>
Occurs when <a href="M_GSF_Historian_Files_ArchiveFile_Rollover">Rollover()</a> to a new ArchiveFile is complete.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_RolloverException">RolloverException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered during the <a href="M_GSF_Historian_Files_ArchiveFile_Rollover">Rollover()</a> process.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_RolloverPreparationComplete">RolloverPreparationComplete</a></td><td>
Occurs when the process of creating a standby ArchiveFile is complete.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_RolloverPreparationException">RolloverPreparationException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered during the standby ArchiveFile creation process.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_RolloverPreparationStart">RolloverPreparationStart</a></td><td>
Occurs when the process of creating a standby ArchiveFile is started.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveFile_RolloverStart">RolloverStart</a></td><td>
Occurs when <a href="M_GSF_Historian_Files_ArchiveFile_Rollover">Rollover()</a> to a new ArchiveFile is started.</td></tr></table>&nbsp;
<a href="#archivefile-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultArchiveOffloadCount">DefaultArchiveOffloadCount</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_ArchiveOffloadCount">ArchiveOffloadCount</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultArchiveOffloadLocation">DefaultArchiveOffloadLocation</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_ArchiveOffloadLocation">ArchiveOffloadLocation</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultArchiveOffloadMaxAge">DefaultArchiveOffloadMaxAge</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_ArchiveOffloadMaxAge">ArchiveOffloadMaxAge</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultArchiveOffloadThreshold">DefaultArchiveOffloadThreshold</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_ArchiveOffloadThreshold">ArchiveOffloadThreshold</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultCacheWrites">DefaultCacheWrites</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_CacheWrites">CacheWrites</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultCompressData">DefaultCompressData</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_CompressData">CompressData</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultConserveMemory">DefaultConserveMemory</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_ConserveMemory">ConserveMemory</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultDataBlockSize">DefaultDataBlockSize</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_DataBlockSize">DataBlockSize</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultDiscardOutOfSequenceData">DefaultDiscardOutOfSequenceData</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_DiscardOutOfSequenceData">DiscardOutOfSequenceData</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultFileAccessMode">DefaultFileAccessMode</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_FileAccessMode">FileAccessMode</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultFileName">DefaultFileName</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_FileName">FileName</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultFileSize">DefaultFileSize</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_FileSize">FileSize</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultFileType">DefaultFileType</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_FileType">FileType</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultLeadTimeTolerance">DefaultLeadTimeTolerance</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_LeadTimeTolerance">LeadTimeTolerance</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultMaxHistoricArchiveFiles">DefaultMaxHistoricArchiveFiles</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_MaxHistoricArchiveFiles">MaxHistoricArchiveFiles</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultMonitorNewArchiveFiles">DefaultMonitorNewArchiveFiles</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_MonitorNewArchiveFiles">MonitorNewArchiveFiles</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultPersistSettings">DefaultPersistSettings</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_PersistSettings">PersistSettings</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultRolloverPreparationThreshold">DefaultRolloverPreparationThreshold</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_RolloverPreparationThreshold">RolloverPreparationThreshold</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Historian_Files_ArchiveFile_DefaultSettingsCategory">DefaultSettingsCategory</a></td><td>
Specifies the default value for the <a href="P_GSF_Historian_Files_ArchiveFile_SettingsCategory">SettingsCategory</a> property.</td></tr></table>&nbsp;
<a href="#archivefile-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#archivefile-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br /><a href="T_GSF_Historian_Files_ArchiveDataPoint">GSF.Historian.Files.ArchiveDataPoint</a><br /><a href="T_GSF_Historian_Files_ArchiveFileAllocationTable">GSF.Historian.Files.ArchiveFileAllocationTable</a><br />