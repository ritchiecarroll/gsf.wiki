# ArchiveReader.Open Method 
 

Opens the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for use.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Open(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fileName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> offloadLocation = ""
)
```

**VB**<br />
``` VB
Public Sub Open ( 
	fileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional offloadLocation As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = ""
)
```

**C++**<br />
``` C++
public:
void Open(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fileName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ offloadLocation = L""
)
```

**F#**<br />
``` F#
member Open : 
        fileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?offloadLocation : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _offloadLocation = defaultArg offloadLocation ""
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
function Open(fileName, offloadLocation);
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Archive .D archive file name.</dd><dt>offloadLocation (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Path to archive offload location.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveReader">ArchiveReader Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />