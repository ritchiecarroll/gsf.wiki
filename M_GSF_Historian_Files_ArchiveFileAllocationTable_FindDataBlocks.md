# ArchiveFileAllocationTable.FindDataBlocks Method (Int32, TimeTag, TimeTag, Boolean)
 

Returns all <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for the specified *historianID* with <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s between the specified *startTime* and *endTime*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>> FindDataBlocks(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID,
	<a href="T_GSF_Historian_TimeTag">TimeTag</a> startTime,
	<a href="T_GSF_Historian_TimeTag">TimeTag</a> endTime,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> preRead = true
)
```

**VB**<br />
``` VB
Public Function FindDataBlocks ( 
	historianID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	startTime As <a href="T_GSF_Historian_TimeTag">TimeTag</a>,
	endTime As <a href="T_GSF_Historian_TimeTag">TimeTag</a>,
	Optional preRead As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>)
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>^>^ FindDataBlocks(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID, 
	<a href="T_GSF_Historian_TimeTag">TimeTag</a>^ startTime, 
	<a href="T_GSF_Historian_TimeTag">TimeTag</a>^ endTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> preRead = true
)
```

**F#**<br />
``` F#
member FindDataBlocks : 
        historianID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        startTime : <a href="T_GSF_Historian_TimeTag">TimeTag</a> * 
        endTime : <a href="T_GSF_Historian_TimeTag">TimeTag</a> * 
        ?preRead : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _preRead = defaultArg preRead true
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>> 

```

**JavaScript**<br />
``` JavaScript
function FindDataBlocks(historianID, startTime, endTime, preRead);
```


#### Parameters
&nbsp;<dl><dt>historianID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Historian identifier.</dd><dt>startTime</dt><dd>Type: <a href="T_GSF_Historian_TimeTag">GSF.Historian.TimeTag</a><br />Start <a href="T_GSF_Historian_TimeTag">TimeTag</a>.</dd><dt>endTime</dt><dd>Type: <a href="T_GSF_Historian_TimeTag">GSF.Historian.TimeTag</a><br />End <a href="T_GSF_Historian_TimeTag">TimeTag</a>.</dd><dt>preRead (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true to pre-read data to locate write cursor.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(<a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>)<br />A collection of <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFileAllocationTable">ArchiveFileAllocationTable Class</a><br /><a href="Overload_GSF_Historian_Files_ArchiveFileAllocationTable_FindDataBlocks">FindDataBlocks Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />