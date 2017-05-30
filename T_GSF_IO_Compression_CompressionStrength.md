# CompressionStrength Enumeration
 

Level of compression enumeration.

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum CompressionStrength
```

**VB**<br />
``` VB
Public Enumeration CompressionStrength
```

**C++**<br />
``` C++
public enum class CompressionStrength
```

**F#**<br />
``` F#
type CompressionStrength
```

**JavaScript**<br />
``` JavaScript
GSF.IO.Compression.CompressionStrength = function();
GSF.IO.Compression.CompressionStrength.createEnum('GSF.IO.Compression.CompressionStrength', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.IO.Compression.CompressionStrength.NoCompression">**NoCompression**</td><td>0</td><td>Disables compression.</td></tr><tr><td /><td target="F:GSF.IO.Compression.CompressionStrength.Standard">**Standard**</td><td>1</td><td>Enables standard compression.</td></tr><tr><td /><td target="F:GSF.IO.Compression.CompressionStrength.MultiPass">**MultiPass**</td><td>2</td><td>Enables multi-pass compression to continue recompressing buffer as long as size continues to shrink.</td></tr></table>

## Remarks
Compression strengths represent tradeoffs on speed of compression vs. effectiveness of compression.

## See Also


#### Reference
<a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />