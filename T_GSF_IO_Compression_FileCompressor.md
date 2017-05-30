# FileCompressor Class
 

Performs basic compression and decompression on a file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.IO.Compression.FileCompressor<br />
**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class FileCompressor
```

**VB**<br />
``` VB
Public NotInheritable Class FileCompressor
```

**C++**<br />
``` C++
public ref class FileCompressor abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type FileCompressor =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.IO.Compression.FileCompressor = function();

Type.createClass(
	'GSF.IO.Compression.FileCompressor');
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_FileCompressor_Compress">Compress(String, String)</a></td><td>
Compress a file using default compression strength (not PKZip compatible...)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_FileCompressor_Compress_1">Compress(String, String, CompressionStrength)</a></td><td>
Compress a file using specified compression strength (not PKZip compatible...)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_FileCompressor_Compress_2">Compress(String, String, CompressionStrength, Action(ProcessProgress(Int64)))</a></td><td>
Compress a file using specified compression strength (not PKZip compatible...)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_FileCompressor_Decompress">Decompress(String, String)</a></td><td>
Uncompress a file compressed with CompressFile (not PKZip compatible...)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_FileCompressor_Decompress_1">Decompress(String, String, Action(ProcessProgress(Int64)))</a></td><td>
Uncompress a file compressed with CompressFile given progress event handler (not PKZip compatible...)</td></tr></table>&nbsp;
<a href="#filecompressor-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />