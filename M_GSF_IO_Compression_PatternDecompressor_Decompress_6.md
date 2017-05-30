# PatternDecompressor.Decompress Method (Int32)
 

Decompresses four bytes of data and writes the data into a 32-bit signed integer.

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Decompress(
	out <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value
)
```

**VB**<br />
``` VB
Public Sub Decompress ( 
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef value As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void Decompress(
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% value
)
```

**F#**<br />
``` F#
member Decompress : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref -> unit 

```

**JavaScript**<br />
``` JavaScript
function Decompress(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The 32-bit integer that the data is to be written to.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_Compression_PatternDecompressor">PatternDecompressor Class</a><br /><a href="Overload_GSF_IO_Compression_PatternDecompressor_Decompress">Decompress Overload</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />