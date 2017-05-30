# ArchiveFileType Enumeration
 

Indicates the type of <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum ArchiveFileType
```

**VB**<br />
``` VB
Public Enumeration ArchiveFileType
```

**C++**<br />
``` C++
public enum class ArchiveFileType
```

**F#**<br />
``` F#
type ArchiveFileType
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.ArchiveFileType = function();
GSF.Historian.Files.ArchiveFileType.createEnum('GSF.Historian.Files.ArchiveFileType', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Historian.Files.ArchiveFileType.Active">**Active**</td><td>0</td><td><a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> is being used for archiving current data.</td></tr><tr><td /><td target="F:GSF.Historian.Files.ArchiveFileType.Standby">**Standby**</td><td>1</td><td><a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> to be used in the rollover process.</td></tr><tr><td /><td target="F:GSF.Historian.Files.ArchiveFileType.Historic">**Historic**</td><td>2</td><td><a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> is full and is not to be used for current data.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />