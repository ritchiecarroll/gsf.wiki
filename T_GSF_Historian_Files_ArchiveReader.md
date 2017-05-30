# ArchiveReader Class
 

Opens a local set of historian files for reading with active archive file being monitored for roll-over.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.Files.ArchiveReader<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ArchiveReader : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Class ArchiveReader
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class ArchiveReader : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type ArchiveReader =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.ArchiveReader = function();

Type.createClass(
	'GSF.Historian.Files.ArchiveReader',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The ArchiveReader type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader__ctor">ArchiveReader</a></td><td>
Creates a new ArchiveReader.</td></tr></table>&nbsp;
<a href="#archivereader-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveReader_ArchiveOffloadLocation">ArchiveOffloadLocation</a></td><td>
Gets the path to the offload location used by the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveReader_FileName">FileName</a></td><td>
Gets the name of the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveReader_IntercomFile">IntercomFile</a></td><td>
Gets the <a href="P_GSF_Historian_Files_ArchiveReader_IntercomFile">IntercomFile</a> used by the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveReader_MetadataFile">MetadataFile</a></td><td>
Gets the <a href="P_GSF_Historian_Files_ArchiveReader_MetadataFile">MetadataFile</a> used by the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveReader_StateFile">StateFile</a></td><td>
Gets the <a href="P_GSF_Historian_Files_ArchiveReader_StateFile">StateFile</a> used by the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveReader_Status">Status</a></td><td>
Gets the descriptive status of the internal <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr></table>&nbsp;
<a href="#archivereader-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_Dispose">Dispose()</a></td><td>
Releases all the resources used by the ArchiveReader object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the ArchiveReader object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the ArchiveReader object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_OnDataReadException">OnDataReadException</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveReader_DataReadException">DataReadException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_OnHistoricFileListBuildComplete">OnHistoricFileListBuildComplete</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveReader_HistoricFileListBuildComplete">HistoricFileListBuildComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_OnHistoricFileListBuildException">OnHistoricFileListBuildException</a></td><td>
Raise the <a href="E_GSF_Historian_Files_ArchiveReader_HistoricFileListBuildException">HistoricFileListBuildException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_OnHistoricFileListBuildStart">OnHistoricFileListBuildStart</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveReader_HistoricFileListBuildStart">HistoricFileListBuildStart</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_OnHistoricFileListUpdated">OnHistoricFileListUpdated</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveReader_HistoricFileListUpdated">HistoricFileListUpdated</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_OnRolloverComplete">OnRolloverComplete</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveReader_RolloverComplete">RolloverComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_OnRolloverStart">OnRolloverStart</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveReader_RolloverStart">RolloverStart</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_Open">Open</a></td><td>
Opens the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for use.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData_2">ReadData(IEnumerable(Int32), Boolean)</a></td><td>
Reads all <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for the specified *historianIDs*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData_9">ReadData(Int32, Boolean)</a></td><td>
Reads all <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData_1">ReadData(IEnumerable(Int32), TimeTag, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData_3">ReadData(IEnumerable(Int32), DateTime, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData_5">ReadData(IEnumerable(Int32), String, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData_8">ReadData(Int32, TimeTag, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData_10">ReadData(Int32, DateTime, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData_12">ReadData(Int32, String, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData">ReadData(IEnumerable(Int32), TimeTag, TimeTag, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData_4">ReadData(IEnumerable(Int32), DateTime, DateTime, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData_6">ReadData(IEnumerable(Int32), String, String, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData_7">ReadData(Int32, TimeTag, TimeTag, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData_11">ReadData(Int32, DateTime, DateTime, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveReader_ReadData_13">ReadData(Int32, String, String, Boolean)</a></td><td>
Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#archivereader-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveReader_DataReadException">DataReadException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while reading <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> from the current or historic <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveReader_HistoricFileListBuildComplete">HistoricFileListBuildComplete</a></td><td>
Occurs when the process of building historic <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> list is complete.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveReader_HistoricFileListBuildException">HistoricFileListBuildException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered in historic <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> list building process.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveReader_HistoricFileListBuildStart">HistoricFileListBuildStart</a></td><td>
Occurs when the process of building historic <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> list is started.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveReader_HistoricFileListUpdated">HistoricFileListUpdated</a></td><td>
Occurs when the historic <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> list is updated to reflect addition or deletion of historic <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>s.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveReader_RolloverComplete">RolloverComplete</a></td><td>
Occurs when <a href="M_GSF_Historian_Files_ArchiveFile_Rollover">Rollover()</a> to a new <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> is complete.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveReader_RolloverStart">RolloverStart</a></td><td>
Occurs when <a href="M_GSF_Historian_Files_ArchiveFile_Rollover">Rollover()</a> to a new <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> is started.</td></tr></table>&nbsp;
<a href="#archivereader-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#archivereader-class">Back to Top</a>

## Remarks
This class is expected to be used as an out-of-process instance of the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> that will properly open archive files as read-only and yield to roll-over processing.

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />