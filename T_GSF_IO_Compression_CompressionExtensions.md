# CompressionExtensions Class
 

Defines extension functions related to compression.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.IO.Compression.CompressionExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class CompressionExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class CompressionExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class CompressionExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type CompressionExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.IO.Compression.CompressionExtensions = function();

Type.createClass(
	'GSF.IO.Compression.CompressionExtensions');
```

The CompressionExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Compress">Compress(Byte[])</a></td><td>
Compress a byte array using standard compression method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Compress_1">Compress(Byte[], CompressionStrength)</a></td><td>
Compress a byte array using specified compression method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Compress_3">Compress(Stream, CompressionStrength)</a></td><td>
Compress a stream using specified compression strength.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Compress_2">Compress(Byte[], Int32, Int32, CompressionStrength)</a></td><td>
Compress a byte array using specified compression method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Compress_4">Compress(Stream, Stream, CompressionStrength, Action(ProcessProgress(Int64)))</a></td><td>
Compress a stream onto given output stream using specified compression strength.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Decompress">Decompress(Byte[])</a></td><td>
Decompress a byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Decompress_2">Decompress(Stream)</a></td><td>
Decompress a stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Decompress_1">Decompress(Byte[], Int32, Int32)</a></td><td>
Decompress a byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Decompress_3">Decompress(Stream, Stream, Action(ProcessProgress(Int64)))</a></td><td>
Decompress a stream onto given output stream.</td></tr></table>&nbsp;
<a href="#compressionextensions-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_Compression_CompressionExtensions_BufferSize">BufferSize</a></td><td>
Default compression buffer size.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_Compression_CompressionExtensions_CompressionVersion">CompressionVersion</a></td><td>
Needed version of this library to uncompress stream (1.0.0 stored as byte 100).</td></tr></table>&nbsp;
<a href="#compressionextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />