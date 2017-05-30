# PatternDecompressor.Decompress Method (Byte)
 

Decompresses four bytes of data and writes the data into an 8-bit integer. The high-order bytes are discarded.

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Decompress(
	out <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> value
)
```

**VB**<br />
``` VB
Public Sub Decompress ( 
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef value As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>
)
```

**C++**<br />
``` C++
public:
void Decompress(
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>% value
)
```

**F#**<br />
``` F#
member Decompress : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> byref -> unit 

```

**JavaScript**<br />
``` JavaScript
function Decompress(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />The 8-bit integer that the data is to be written to.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_Compression_PatternDecompressor">PatternDecompressor Class</a><br /><a href="Overload_GSF_IO_Compression_PatternDecompressor_Decompress">Decompress Overload</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />