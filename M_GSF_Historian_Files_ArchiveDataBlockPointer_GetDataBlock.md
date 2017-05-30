# ArchiveDataBlockPointer.GetDataBlock Method 
 

Gets the <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> associated with this <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> GetDataBlock(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> preRead
)
```

**VB**<br />
``` VB
Public Function GetDataBlock ( 
	preRead As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>^ GetDataBlock(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> preRead
)
```

**F#**<br />
``` F#
member GetDataBlock : 
        preRead : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> 

```

**JavaScript**<br />
``` JavaScript
function GetDataBlock(preRead);
```


#### Parameters
&nbsp;<dl><dt>preRead</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true to pre-read data to locate write cursor.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a><br />The <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> associated with this <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a>.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />