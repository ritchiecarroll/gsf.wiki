# ArchiveFileAllocationTable Class
 

Represents the File Allocation Table of an <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.Files.ArchiveFileAllocationTable<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ArchiveFileAllocationTable : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**VB**<br />
``` VB
Public Class ArchiveFileAllocationTable
	Implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**C++**<br />
``` C++
public ref class ArchiveFileAllocationTable : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**F#**<br />
``` F#
type ArchiveFileAllocationTable =  
    class
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.ArchiveFileAllocationTable = function();

Type.createClass(
	'GSF.Historian.Files.ArchiveFileAllocationTable',
	null,
	<a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a>);
```

The ArchiveFileAllocationTable type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFileAllocationTable_BinaryLength">BinaryLength</a></td><td>
Gets the length of the ArchiveFileAllocationTable.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFileAllocationTable_DataBlockCount">DataBlockCount</a></td><td>
Gets the total number of <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFileAllocationTable_DataBlockPointers">DataBlockPointers</a></td><td>
Gets the <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a>s to the <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFileAllocationTable_DataBlocksAvailable">DataBlocksAvailable</a></td><td>
Gets the number of unused <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFileAllocationTable_DataBlockSize">DataBlockSize</a></td><td>
Gets the size (in KB) of a single <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFileAllocationTable_DataBlocksUsed">DataBlocksUsed</a></td><td>
Gets the number of used <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFileAllocationTable_DataPointsArchived">DataPointsArchived</a></td><td>
Gets or sets the number <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s archived by the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFileAllocationTable_DataPointsReceived">DataPointsReceived</a></td><td>
Gets or sets the number <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s received by the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for archival.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFileAllocationTable_FileEndTime">FileEndTime</a></td><td>
Gets or sets the <a href="T_GSF_Historian_TimeTag">TimeTag</a> of the newest <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveFileAllocationTable_FileStartTime">FileStartTime</a></td><td>
Gets or sets the <a href="T_GSF_Historian_TimeTag">TimeTag</a> of the oldest <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr></table>&nbsp;
<a href="#archivefileallocationtable-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFileAllocationTable_Extend">Extend()</a></td><td>
Extends the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> by one <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFileAllocationTable_Extend_1">Extend(Int32)</a></td><td>
Extends the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> by the specified number of <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFileAllocationTable_FindDataBlock">FindDataBlock</a></td><td>
Returns the first <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFileAllocationTable_FindDataBlocks_2">FindDataBlocks(Int32, Boolean)</a></td><td>
Returns all <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFileAllocationTable_FindDataBlocks_1">FindDataBlocks(Int32, TimeTag, Boolean)</a></td><td>
Returns all <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for the specified *historianID* with <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a> points later than the specified *startTime*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFileAllocationTable_FindDataBlocks">FindDataBlocks(Int32, TimeTag, TimeTag, Boolean)</a></td><td>
Returns all <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for the specified *historianID* with <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s between the specified *startTime* and *endTime*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFileAllocationTable_FindLastDataBlock">FindLastDataBlock</a></td><td>
Returns the last <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFileAllocationTable_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the ArchiveFileAllocationTable and copies it into the given buffer, for <a href="P_GSF_Historian_Files_ArchiveFileAllocationTable_BinaryLength">BinaryLength</a> bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFileAllocationTable_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes object by parsing the specified *buffer* containing a binary image.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveFileAllocationTable_Save">Save</a></td><td>
Saves the ArchiveFileAllocationTable data to the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#archivefileallocationtable-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_BinaryImage">BinaryImage</a></td><td>
Returns a binary image of an object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_CopyBinaryImageToStream">CopyBinaryImageToStream</a></td><td>
Copies binary image of object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_PhasorProtocols_Common_CopyImage">CopyImage</a></td><td>
This is a common optimized block copy function for any kind of data.
 (Defined by <a href="T_GSF_PhasorProtocols_Common">Common</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_ParseBinaryImageFromStream">ParseBinaryImageFromStream</a></td><td>
Parses binary image of object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr></table>&nbsp;
<a href="#archivefileallocationtable-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br /><a href="T_GSF_Historian_Files_ArchiveFile">GSF.Historian.Files.ArchiveFile</a><br /><a href="T_GSF_Historian_Files_ArchiveDataBlock">GSF.Historian.Files.ArchiveDataBlock</a><br /><a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">GSF.Historian.Files.ArchiveDataBlockPointer</a><br />