# CompressionExtensions.Compress Method (Stream, CompressionStrength)
 

Compress a stream using specified compression strength.

**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a> Compress(
	this <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> source,
	<a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a> strength
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function Compress ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	strength As <a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a>^ Compress(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ source, 
	<a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a> strength
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Compress : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        strength : <a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.Compression.CompressionExtensions.Compress = function(source, strength);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> to compress.</dd><dt>strength</dt><dd>Type: <a href="T_GSF_IO_Compression_CompressionStrength">GSF.IO.Compression.CompressionStrength</a><br />The <a href="T_GSF_IO_Compression_CompressionStrength">CompressionStrength</a> of the compression.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a><br />Returns a <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a> of the compressed <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
This returns a memory stream of the compressed results, if the incoming stream is very large this will consume a large amount memory. In this case use the overload that takes the destination stream as a parameter instead.

## See Also


#### Reference
<a href="T_GSF_IO_Compression_CompressionExtensions">CompressionExtensions Class</a><br /><a href="Overload_GSF_IO_Compression_CompressionExtensions_Compress">Compress Overload</a><br /><a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />