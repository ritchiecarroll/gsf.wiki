# PatternCompressor.CompressedBuffer Property 
 

Gets or sets the buffer into which compressed values are written.

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] CompressedBuffer { get; set; }
```

**VB**<br />
``` VB
Public Property CompressedBuffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
	Get
	Set
```

**C++**<br />
``` C++
public:
property array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ CompressedBuffer {
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ get ();
	void set (array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ value);
}
```

**F#**<br />
``` F#
member CompressedBuffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] with get, set

```

**JavaScript**<br />
``` JavaScript
function get_CompressedBuffer();
function set_CompressedBuffer(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]

## Remarks
When setting the compressed buffer, the new buffer is assumed to be empty (<a href="P_GSF_IO_Compression_PatternCompressor_CompressedBufferLength">CompressedBufferLength</a> is set to zero).

## See Also


#### Reference
<a href="T_GSF_IO_Compression_PatternCompressor">PatternCompressor Class</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />