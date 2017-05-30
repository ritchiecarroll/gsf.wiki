# DataType Enumeration
 

Indicates the type of data being archived for a <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum DataType
```

**VB**<br />
``` VB
Public Enumeration DataType
```

**C++**<br />
``` C++
public enum class DataType
```

**F#**<br />
``` F#
type DataType
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.DataType = function();
GSF.Historian.Files.DataType.createEnum('GSF.Historian.Files.DataType', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Historian.Files.DataType.Analog">**Analog**</td><td>0</td><td>Data value is analog in nature.</td></tr><tr><td /><td target="F:GSF.Historian.Files.DataType.Digital">**Digital**</td><td>1</td><td>Data value is digital in nature.</td></tr><tr><td /><td target="F:GSF.Historian.Files.DataType.Composed">**Composed**</td><td>2</td><td>Data value is calculated based on an equation upon retrieval.</td></tr><tr><td /><td target="F:GSF.Historian.Files.DataType.Constant">**Constant**</td><td>3</td><td>Data value is a constant and no real-time time-series data is received.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />