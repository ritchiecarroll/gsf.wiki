# PatternCompressor Constructor 
 

Creates a new instance of the PatternCompressor with the given compression strength.

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public PatternCompressor(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> compressionStrength = 5
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional compressionStrength As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> = 5
)
```

**C++**<br />
``` C++
public:
PatternCompressor(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> compressionStrength = 5
)
```

**F#**<br />
``` F#
new : 
        ?compressionStrength : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> 
(* Defaults:
        let _compressionStrength = defaultArg compressionStrength 5
*)
-> PatternCompressor
```

**JavaScript**<br />
``` JavaScript
GSF.IO.Compression.PatternCompressor = function(compressionStrength);
```


#### Parameters
&nbsp;<dl><dt>compressionStrength (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The compression strength of the PatternCompressor.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_Compression_PatternCompressor">PatternCompressor Class</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />