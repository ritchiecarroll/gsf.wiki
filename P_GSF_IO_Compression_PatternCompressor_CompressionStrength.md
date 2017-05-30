# PatternCompressor.CompressionStrength Property 
 

Gets or sets the compression strength of the PatternCompressor.

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> CompressionStrength { get; set; }
```

**VB**<br />
``` VB
Public Property CompressionStrength As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> CompressionStrength {
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> value);
}
```

**F#**<br />
``` F#
member CompressionStrength : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_CompressionStrength();
function set_CompressionStrength(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>

## Remarks
When setting the compression strength, the PatternCompressor is automatically reset (the back buffer is emptied).

## See Also


#### Reference
<a href="T_GSF_IO_Compression_PatternCompressor">PatternCompressor Class</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />