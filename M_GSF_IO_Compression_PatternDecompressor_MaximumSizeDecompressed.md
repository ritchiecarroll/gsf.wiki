# PatternDecompressor.MaximumSizeDecompressed Method 
 

Given the size of a compressed buffer, provides the maximum possible size of the decompressed data.

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaximumSizeDecompressed(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> compressedLength
)
```

**VB**<br />
``` VB
Public Shared Function MaximumSizeDecompressed ( 
	compressedLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaximumSizeDecompressed(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> compressedLength
)
```

**F#**<br />
``` F#
static member MaximumSizeDecompressed : 
        compressedLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.Compression.PatternDecompressor.MaximumSizeDecompressed = function(compressedLength);
```


#### Parameters
&nbsp;<dl><dt>compressedLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Size of the compressed buffer.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The maximum possible size of the data after decompression.

## See Also


#### Reference
<a href="T_GSF_IO_Compression_PatternDecompressor">PatternDecompressor Class</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />