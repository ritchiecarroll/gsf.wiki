# TimeSortedArchiveFileScanner Class
 

Reads a series of data points from an <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> in sorted order.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.Files.TimeSortedArchiveFileScanner<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class TimeSortedArchiveFileScanner : <a href="T_GSF_Historian_Files_IArchiveFileScanner">IArchiveFileScanner</a>
```

**VB**<br />
``` VB
Public Class TimeSortedArchiveFileScanner
	Implements <a href="T_GSF_Historian_Files_IArchiveFileScanner">IArchiveFileScanner</a>
```

**C++**<br />
``` C++
public ref class TimeSortedArchiveFileScanner : <a href="T_GSF_Historian_Files_IArchiveFileScanner">IArchiveFileScanner</a>
```

**F#**<br />
``` F#
type TimeSortedArchiveFileScanner =  
    class
        interface <a href="T_GSF_Historian_Files_IArchiveFileScanner">IArchiveFileScanner</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.TimeSortedArchiveFileScanner = function();

Type.createClass(
	'GSF.Historian.Files.TimeSortedArchiveFileScanner',
	null,
	<a href="T_GSF_Historian_Files_IArchiveFileScanner">GSF.Historian.Files.IArchiveFileScanner</a>);
```

The TimeSortedArchiveFileScanner type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_TimeSortedArchiveFileScanner__ctor">TimeSortedArchiveFileScanner</a></td><td>
Initializes a new instance of the TimeSortedArchiveFileScanner class</td></tr></table>&nbsp;
<a href="#timesortedarchivefilescanner-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_TimeSortedArchiveFileScanner_DataReadExceptionHandler">DataReadExceptionHandler</a></td><td>
Gets or sets the handler used to handle errors that occur while scanning the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_TimeSortedArchiveFileScanner_EndTime">EndTime</a></td><td>
Gets or sets the maximum value of the timestamps of the data points returned by the scanner.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_TimeSortedArchiveFileScanner_FileAllocationTable">FileAllocationTable</a></td><td>
Gets or sets the file allocation table of the file that this scanner is reading from.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_TimeSortedArchiveFileScanner_HistorianIDs">HistorianIDs</a></td><td>
Gets or sets the collection of point IDs to be scanned from the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_TimeSortedArchiveFileScanner_ResumeFrom">ResumeFrom</a></td><td>
Gets or sets the data point from which to resume the scan if it was interrupted by a rollover.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_TimeSortedArchiveFileScanner_StartTime">StartTime</a></td><td>
Gets or sets the minimum value of the timestamps of the data points returned by the scanner.</td></tr></table>&nbsp;
<a href="#timesortedarchivefilescanner-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_TimeSortedArchiveFileScanner_Read">Read</a></td><td>
Reads all <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>s in time sorted order for the specified historian IDs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#timesortedarchivefilescanner-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#timesortedarchivefilescanner-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />