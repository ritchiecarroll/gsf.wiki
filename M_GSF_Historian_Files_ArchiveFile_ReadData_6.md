# ArchiveFile.ReadData Method (IEnumerable(Int32), String, String, Boolean)
 

Reads <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s from the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> ReadData(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> historianIDs,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> startTime,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> endTime,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> timeSorted = true
)
```

**VB**<br />
``` VB
Public Function ReadData ( 
	historianIDs As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>),
	startTime As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	endTime As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional timeSorted As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^ ReadData(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ historianIDs, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ startTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ endTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> timeSorted = true
) sealed
```

**F#**<br />
``` F#
abstract ReadData : 
        historianIDs : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> * 
        startTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        endTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?timeSorted : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _timeSorted = defaultArg timeSorted true
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> 
override ReadData : 
        historianIDs : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> * 
        startTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        endTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?timeSorted : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _timeSorted = defaultArg timeSorted true
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> 
```

**JavaScript**<br />
``` JavaScript
function ReadData(historianIDs, startTime, endTime, timeSorted);
```


#### Parameters
&nbsp;<dl><dt>historianIDs</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />Historian identifiers for which <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s are to be retrieved.</dd><dt>startTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /><a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> representation of the start time (in UTC) for the <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s to be retrieved.</dd><dt>endTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /><a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> representation of the end time (in UTC) for the <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s to be retrieved.</dd><dt>timeSorted (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Indicates whether the data retrieved from the archive should be time sorted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)<br /><a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> object containing zero or more <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s.

#### Implements
<a href="M_GSF_Historian_IArchive_ReadData_1">IArchive.ReadData(IEnumerable(Int32), String, String, Boolean)</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="Overload_GSF_Historian_Files_ArchiveFile_ReadData">ReadData Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />