# MetadataFileLegacyMode Enumeration
 

Defines legacy operational modes for the <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum MetadataFileLegacyMode
```

**VB**<br />
``` VB
Public Enumeration MetadataFileLegacyMode
```

**C++**<br />
``` C++
public enum class MetadataFileLegacyMode
```

**F#**<br />
``` F#
type MetadataFileLegacyMode
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.MetadataFileLegacyMode = function();
GSF.Historian.Files.MetadataFileLegacyMode.createEnum('GSF.Historian.Files.MetadataFileLegacyMode', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Historian.Files.MetadataFileLegacyMode.Disabled">**Disabled**</td><td>0</td><td>Only use new "..._dbase.dat2" format.</td></tr><tr><td /><td target="F:GSF.Historian.Files.MetadataFileLegacyMode.Compatible">**Compatible**</td><td>1</td><td>Use new "..._dbase.dat2" format and also maintain a legacy "..._dbase.dat" file.</td></tr><tr><td /><td target="F:GSF.Historian.Files.MetadataFileLegacyMode.Enabled">**Enabled**</td><td>2</td><td>Only use legacy "..._dbase.dat" file.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />