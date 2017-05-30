# ArchiveFileAllocationTable.Save Method 
 

Saves the <a href="T_GSF_Historian_Files_ArchiveFileAllocationTable">ArchiveFileAllocationTable</a> data to the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Save(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> forceFlush = false
)
```

**VB**<br />
``` VB
Public Sub Save ( 
	Optional forceFlush As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
)
```

**C++**<br />
``` C++
public:
void Save(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> forceFlush = false
)
```

**F#**<br />
``` F#
member Save : 
        ?forceFlush : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _forceFlush = defaultArg forceFlush false
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
function Save(forceFlush);
```


#### Parameters
&nbsp;<dl><dt>forceFlush (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Forces an immediate disk flush for save.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFileAllocationTable">ArchiveFileAllocationTable Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />