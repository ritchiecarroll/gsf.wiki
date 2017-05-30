# PatternCompressor.Compress Method (ISupportBinaryImage)
 

Compresses the given value and places it in the compressed buffer.

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Compress(
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> value
)
```

**VB**<br />
``` VB
Public Function Compress ( 
	value As <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Compress(
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>^ value
)
```

**F#**<br />
``` F#
member Compress : 
        value : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
function Compress(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a><br />The value to be compressed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The size, in bytes, of the compressed value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*value* cannot be null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_IO_Compression_PatternCompressor">PatternCompressor Class</a><br /><a href="Overload_GSF_IO_Compression_PatternCompressor_Compress">Compress Overload</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />