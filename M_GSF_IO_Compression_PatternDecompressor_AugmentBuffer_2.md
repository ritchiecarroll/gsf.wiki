# PatternDecompressor.AugmentBuffer Method (Byte[], Int32, Int32)
 

Inserts the given data into the data buffer for decompression.

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AugmentBuffer(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] data,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> offset,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dataLength
)
```

**VB**<br />
``` VB
Public Sub AugmentBuffer ( 
	data As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	offset As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	dataLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void AugmentBuffer(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ data, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> offset, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> dataLength
)
```

**F#**<br />
``` F#
member AugmentBuffer : 
        data : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        dataLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function AugmentBuffer(data, offset, dataLength);
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The data to be inserted into the data buffer.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The amount of data to be ignored at the beginning of the buffer.</dd><dt>dataLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The amount of data to be taken from the given buffer and placed in the data buffer.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_Compression_PatternDecompressor">PatternDecompressor Class</a><br /><a href="Overload_GSF_IO_Compression_PatternDecompressor_AugmentBuffer">AugmentBuffer Overload</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />