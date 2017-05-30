# ArchiveFile.Open Method 
 

Opens the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> for use.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Open()
```

**VB**<br />
``` VB
Public Sub Open
```

**C++**<br />
``` C++
public:
virtual void Open() sealed
```

**F#**<br />
``` F#
abstract Open : unit -> unit 
override Open : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Open();
```


#### Implements
<a href="M_GSF_Historian_IArchive_Open">IArchive.Open()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>One or all of the <a href="P_GSF_Historian_Files_ArchiveFile_StateFile">StateFile</a>, <a href="P_GSF_Historian_Files_ArchiveFile_IntercomFile">IntercomFile</a> or <a href="P_GSF_Historian_Files_ArchiveFile_MetadataFile">MetadataFile</a> properties are not set.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />