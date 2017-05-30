# StreamExtensions Class
 

Defines extension functions related to <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> manipulation.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.IO.StreamExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class StreamExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class StreamExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class StreamExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type StreamExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.IO.StreamExtensions = function();

Type.createClass(
	'GSF.IO.StreamExtensions');
```

The StreamExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_CopyStream">CopyStream</a></td><td> **Obsolete. **
Copies input <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> onto output <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_CopyTo">CopyTo</a></td><td>
Writes the contents of a stream to the provided stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Read7BitUInt32">Read7BitUInt32</a></td><td>
Reads the 7-bit encoded value from the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadAll">ReadAll</a></td><td>
Reads all of the provided bytes. Will not return prematurely, but continue to execute a <a href="http://msdn2.microsoft.com/en-us/library/29tb55d8" target="_blank">Read(Byte[], Int32, Int32)</a> command until the entire *length* has been read.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadBoolean">ReadBoolean</a></td><td>
Reads the value from the stream in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadBytes">ReadBytes(Stream)</a></td><td>
Reads a byte array from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>. The number of bytes should be prefixed in the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadBytes_1">ReadBytes(Stream, Int32)</a></td><td>
Reads a byte array from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>. The number of bytes should be prefixed in the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadChar">ReadChar</a></td><td>
Reads the value from the stream in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadDateTime">ReadDateTime</a></td><td>
Reads the value from the stream in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadDecimal">ReadDecimal</a></td><td>
Reads a decimal from the stream in Little Endian bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadDouble">ReadDouble</a></td><td>
Reads the value from the stream in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadGuid">ReadGuid</a></td><td>
Reads a Guid from the stream in Little Endian bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadInt16">ReadInt16</a></td><td>
Reads the value from the stream in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadInt32">ReadInt32</a></td><td>
Reads the value from the stream in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadInt32Collection">ReadInt32Collection</a></td><td>
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadInt64">ReadInt64</a></td><td>
Reads the value from the stream in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadNextByte">ReadNextByte</a></td><td>
Read a byte from the stream. Will throw an exception if the end of the stream has been reached.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadNullableString">ReadNullableString</a></td><td>
Reads a string from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> that was encoded in UTF8. Value can be null and is prefixed with a boolean.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadObject">ReadObject</a></td><td>
Reads an object from a stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadSByte">ReadSByte</a></td><td>
Reads the value from the stream in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadSingle">ReadSingle</a></td><td>
Reads the value from the stream in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadStream">ReadStream</a></td><td>
Reads entire <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> contents, and returns <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> array of data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadString">ReadString</a></td><td>
Reads a string from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> that was encoded in UTF8.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadStringCollection">ReadStringCollection</a></td><td>
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadUInt16">ReadUInt16</a></td><td>
Reads the value from the stream in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadUInt32">ReadUInt32</a></td><td>
Reads the value from the stream in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_ReadUInt64">ReadUInt64</a></td><td>
Reads the value from the stream in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write">Write(Stream, Boolean)</a></td><td>
Writes the supplied *value* to *stream* in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_1">Write(Stream, Byte)</a></td><td>
Writes the supplied *value* to  in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_2">Write(Stream, Byte[])</a></td><td>
Writes the entire buffer to the *stream*</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_3">Write(Stream, Char)</a></td><td>
Writes the supplied *value* to *stream* in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_4">Write(Stream, DateTime)</a></td><td>
Writes the supplied *value* to *stream* in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_5">Write(Stream, Decimal)</a></td><td>
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_6">Write(Stream, Double)</a></td><td>
Writes the supplied *value* to *stream* in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_7">Write(Stream, Guid)</a></td><td>
Writes a guid in little endian bytes to the stream</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_8">Write(Stream, Int16)</a></td><td>
Writes the supplied *value* to *stream* in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_9">Write(Stream, Int32)</a></td><td>
Writes the supplied *value* to *stream* in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_10">Write(Stream, Int64)</a></td><td>
Writes the supplied *value* to *stream* in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_11">Write(Stream, SByte)</a></td><td>
Writes the supplied *value* to *stream* in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_12">Write(Stream, Single)</a></td><td>
Writes the supplied *value* to *stream* in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_13">Write(Stream, String)</a></td><td>
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_14">Write(Stream, UInt16)</a></td><td>
Writes the supplied *value* to *stream* in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_15">Write(Stream, UInt32)</a></td><td>
Writes the supplied *value* to *stream* in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_Write_16">Write(Stream, UInt64)</a></td><td>
Writes the supplied *value* to *stream* in little endian format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_WriteCollection">WriteCollection(Stream, ICollection(Int32))</a></td><td>
Writes the supplied Collection to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_WriteCollection_1">WriteCollection(Stream, ICollection(String))</a></td><td>
Writes the supplied Collection to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_WriteNullable">WriteNullable</a></td><td>
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding with a prefix if the value is null</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_WriteObject">WriteObject</a></td><td>
Encodes an object on a stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_StreamExtensions_WriteWithLength">WriteWithLength</a></td><td>
Writes the supplied *value* to *stream* along with prefixing the length so it can be properly read as a unit.</td></tr></table>&nbsp;
<a href="#streamextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_IO">GSF.IO Namespace</a><br />