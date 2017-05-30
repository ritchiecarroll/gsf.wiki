# ArchiveFileAllocationTable.DataBlockPointers Property 
 

Gets the <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a>s to the <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a>> DataBlockPointers { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property DataBlockPointers As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a>)
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a>^>^ DataBlockPointers {
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a>^>^ get ();
}
```

**F#**<br />
``` F#
member DataBlockPointers : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a>> with get

```

**JavaScript**<br />
``` JavaScript
function get_DataBlockPointers();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_GSF_Historian_Files_ArchiveDataBlockPointer">ArchiveDataBlockPointer</a>)

## Remarks
WARNING: DataBlockPointers is not thread safe. Synchronized access is required.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFileAllocationTable">ArchiveFileAllocationTable Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />