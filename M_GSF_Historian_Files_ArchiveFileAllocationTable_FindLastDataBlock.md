# ArchiveFileAllocationTable.FindLastDataBlock Method 
 

Returns the last <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for the specified *historianID*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> FindLastDataBlock(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> preRead = true
)
```

**VB**<br />
``` VB
Public Function FindLastDataBlock ( 
	historianID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	Optional preRead As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>^ FindLastDataBlock(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> preRead = true
)
```

**F#**<br />
``` F#
member FindLastDataBlock : 
        historianID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?preRead : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _preRead = defaultArg preRead true
*)
-> <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> 

```

**JavaScript**<br />
``` JavaScript
function FindLastDataBlock(historianID, preRead);
```


#### Parameters
&nbsp;<dl><dt>historianID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Historian identifier.</dd><dt>preRead (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true to pre-read data to locate write cursor.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a><br /><a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> object if a match is found; otherwise null.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFileAllocationTable">ArchiveFileAllocationTable Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />