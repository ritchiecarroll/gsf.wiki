# CompressionExtensions.Compress Method (Stream, Stream, CompressionStrength, Action(ProcessProgress(Int64)))
 

Compress a stream onto given output stream using specified compression strength.

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Compress(
	this <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> destination,
	<a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a> strength,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a>>> progressHandler
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub Compress ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	destination As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	strength As <a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a>,
	progressHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>))
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void Compress(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ destination, 
	<a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a> strength, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a>>^>^ progressHandler
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Compress : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        destination : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        strength : <a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a> * 
        progressHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a>>> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.Compression.CompressionExtensions.Compress = function(source, destination, strength, progressHandler);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> to compress.</dd><dt>destination</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> destination.</dd><dt>strength</dt><dd>Type: <a href="T_GSF_IO_Compression_CompressionStrength">GSF.IO.Compression.CompressionStrength</a><br />The <a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a> of the compression.</dd><dt>progressHandler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>))<br />The progress handler to check progress.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_IO_Compression_CompressionExtensions">CompressionExtensions Class</a><br /><a href="Overload_GSF_IO_Compression_CompressionExtensions_Compress">Compress Overload</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />