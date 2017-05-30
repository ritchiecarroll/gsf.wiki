# PatternCompressor Class
 

Defines functions used for high-speed pattern compression against native types.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.IO.Compression.PatternCompressor<br />
**Namespace:**&nbsp;<a href="N_GSF_IO_Compression">GSF.IO.Compression</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class PatternCompressor
```

**VB**<br />
``` VB
Public Class PatternCompressor
```

**C++**<br />
``` C++
public ref class PatternCompressor
```

**F#**<br />
``` F#
type PatternCompressor =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.IO.Compression.PatternCompressor = function();

Type.createClass(
	'GSF.IO.Compression.PatternCompressor');
```

The PatternCompressor type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor__ctor">PatternCompressor</a></td><td>
Creates a new instance of the PatternCompressor with the given compression strength.</td></tr></table>&nbsp;
<a href="#patterncompressor-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_Compression_PatternCompressor_CompressedBuffer">CompressedBuffer</a></td><td>
Gets or sets the buffer into which compressed values are written.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_Compression_PatternCompressor_CompressedBufferLength">CompressedBufferLength</a></td><td>
Gets the amount of compressed data in the compressed buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_Compression_PatternCompressor_CompressionStrength">CompressionStrength</a></td><td>
Gets or sets the compression strength of the PatternCompressor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_Compression_PatternCompressor_MaxCompressedBufferLength">MaxCompressedBufferLength</a></td><td>
Gets or sets the maximum compressed buffer length.</td></tr></table>&nbsp;
<a href="#patterncompressor-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Compress_1">Compress(Byte)</a></td><td>
Compresses the given value and places it in the compressed buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Compress_2">Compress(Byte[])</a></td><td>
Compresses all of the data in the given *buffer*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Compress_5">Compress(Double)</a></td><td>
Compresses the given value and places it in the compressed buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Compress_6">Compress(Int16)</a></td><td>
Compresses the given value and places it in the compressed buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Compress_7">Compress(Int32)</a></td><td>
Compresses the given value and places it in the compressed buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Compress_8">Compress(Int64)</a></td><td>
Compresses the given value and places it in the compressed buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Compress_9">Compress(Single)</a></td><td>
Compresses the given value and places it in the compressed buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Compress_10">Compress(UInt16)</a></td><td>
Compresses the given value and places it in the compressed buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Compress_11">Compress(UInt32)</a></td><td>
Compresses the given value and places it in the compressed buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Compress_12">Compress(UInt64)</a></td><td>
Compresses the given value and places it in the compressed buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Compress">Compress(ISupportBinaryImage)</a></td><td>
Compresses the given value and places it in the compressed buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Compress_3">Compress(Byte[], Int32)</a></td><td>
Compresses *length* bytes of data in the given *buffer*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Compress_4">Compress(Byte[], Int32, Int32)</a></td><td>
Compresses *length* bytes of data in the given *buffer*, starting at *offset*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_CompressBuffer">CompressBuffer</a></td><td>
Compress a byte array containing a sequential list of 32-bit structures (e.g., floating point numbers, integers or unsigned integers) using a patterned compression method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_EmptyCompressedBuffer">EmptyCompressedBuffer</a></td><td>
Sets <a href="P_GSF_IO_Compression_PatternCompressor_CompressedBufferLength">CompressedBufferLength</a> to zero and allows the compressor to write over the values in the compressed buffer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Compression_PatternCompressor_Reset">Reset</a></td><td>
Resets the compressor by flushing the back buffer. Subsequent calls to the Compress methods will not be compressed using previously compressed values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#patterncompressor-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#patterncompressor-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_IO_Compression">GSF.IO.Compression Namespace</a><br />