# CompressionStyle Enumeration
 

Enumeration which defines the types of compression used in PQDIF files.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum CompressionStyle
```

**VB**<br />
``` VB
Public Enumeration CompressionStyle
```

**C++**<br />
``` C++
public enum class CompressionStyle
```

**F#**<br />
``` F#
type CompressionStyle
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Physical.CompressionStyle = function();
GSF.PQDIF.Physical.CompressionStyle.createEnum('GSF.PQDIF.Physical.CompressionStyle', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PQDIF.Physical.CompressionStyle.None">**None**</td><td>0</td><td>No compression.</td></tr><tr><td /><td target="F:GSF.PQDIF.Physical.CompressionStyle.TotalFile">**TotalFile**</td><td>1</td><td>Compress the entire file after the container record. This compression style is deprecated and is currently not supported by this PQDIF library.</td></tr><tr><td /><td target="F:GSF.PQDIF.Physical.CompressionStyle.RecordLevel">**RecordLevel**</td><td>2</td><td>Compress the body of each record.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />