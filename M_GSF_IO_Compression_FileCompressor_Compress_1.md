# FileCompressor.Compress Method (String, String, CompressionStrength)
 

Compress a file using specified compression strength (not PKZip compatible...)

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Compress(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sourceFileName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> destinationFileName,
	<a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a> strength
)
```

**VB**<br />
``` VB
Public Shared Sub Compress ( 
	sourceFileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	destinationFileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	strength As <a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a>
)
```

**C++**<br />
``` C++
public:
static void Compress(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sourceFileName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ destinationFileName, 
	<a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a> strength
)
```

**F#**<br />
``` F#
static member Compress : 
        sourceFileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        destinationFileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        strength : <a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.Compression.FileCompressor.Compress = function(sourceFileName, destinationFileName, strength);
```


#### Parameters
&nbsp;<dl><dt>sourceFileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Source file name.</dd><dt>destinationFileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Destination file name.</dd><dt>strength</dt><dd>Type: <a href="T_GSF_IO_Compression_CompressionStrength">GSF.IO.Compression.CompressionStrength</a><br />Stength of compression to apply.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_Compression_FileCompressor">FileCompressor Class</a><br /><a href="Overload_GSF_IO_Compression_FileCompressor_Compress">Compress Overload</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />