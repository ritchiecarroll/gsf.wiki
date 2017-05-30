# ArchiveDataBlock Class
 

Represents a block of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s in an <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.Files.ArchiveDataBlock<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ArchiveDataBlock
```

**VB**<br />
``` VB
Public Class ArchiveDataBlock
```

**C++**<br />
``` C++
public ref class ArchiveDataBlock
```

**F#**<br />
``` F#
type ArchiveDataBlock =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.ArchiveDataBlock = function();

Type.createClass(
	'GSF.Historian.Files.ArchiveDataBlock');
```

The ArchiveDataBlock type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataBlock_Capacity">Capacity</a></td><td>
Gets the maximum number of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s that can be stored in the ArchiveDataBlock.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataBlock_Index">Index</a></td><td>
Gets the 0-based index of the ArchiveDataBlock.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataBlock_IsActive">IsActive</a></td><td>
Gets a boolean value that indicates whether the ArchiveDataBlock is being actively used.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataBlock_Location">Location</a></td><td>
Gets the start location (byte position) of the ArchiveDataBlock in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataBlock_SlotsAvailable">SlotsAvailable</a></td><td>
Gets the number of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s that can to written to the ArchiveDataBlock.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_ArchiveDataBlock_SlotsUsed">SlotsUsed</a></td><td>
Gets the number of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s that have been written to the ArchiveDataBlock.</td></tr></table>&nbsp;
<a href="#archivedatablock-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataBlock_OnDataReadException">OnDataReadException</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveDataBlock_DataReadException">DataReadException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataBlock_OnDataWriteException">OnDataWriteException</a></td><td>
Raises the <a href="E_GSF_Historian_Files_ArchiveDataBlock_DataWriteException">DataWriteException</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataBlock_Read">Read</a></td><td>
Reads existing <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the ArchiveDataBlock.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataBlock_Reset">Reset</a></td><td>
Resets the ArchiveDataBlock by overwriting existing <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s with empty <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataBlock_Write">Write(IDataPoint, Boolean)</a></td><td>
Writes the *dataPoint* to the ArchiveDataBlock.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_ArchiveDataBlock_Write_1">Write(IDataPoint, Exception)</a></td><td>
Writes the *dataPoint* to the ArchiveDataBlock.</td></tr></table>&nbsp;
<a href="#archivedatablock-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveDataBlock_DataReadException">DataReadException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while reading <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> from the ArchiveDataBlock.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Files_ArchiveDataBlock_DataWriteException">DataWriteException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while writing <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> to the ArchiveDataBlock.</td></tr></table>&nbsp;
<a href="#archivedatablock-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#archivedatablock-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br /><a href="T_GSF_Historian_Files_ArchiveFile">GSF.Historian.Files.ArchiveFile</a><br /><a href="T_GSF_Historian_Files_ArchiveDataPoint">GSF.Historian.Files.ArchiveDataPoint</a><br />