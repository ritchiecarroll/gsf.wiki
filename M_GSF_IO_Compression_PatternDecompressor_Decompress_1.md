# PatternDecompressor.Decompress Method (Byte[])
 

Decompresses enough bytes of data to fill up the *buffer*.

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Decompress(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer
)
```

**VB**<br />
``` VB
Public Sub Decompress ( 
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
)
```

**C++**<br />
``` C++
public:
void Decompress(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer
)
```

**F#**<br />
``` F#
member Decompress : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> unit 

```

**JavaScript**<br />
``` JavaScript
function Decompress(buffer);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The buffer that holds the data.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*buffer* cannot be null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*buffer* length must be a multiple of four.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_IO_Compression_PatternDecompressor">PatternDecompressor Class</a><br /><a href="Overload_GSF_IO_Compression_PatternDecompressor_Decompress">Decompress Overload</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />