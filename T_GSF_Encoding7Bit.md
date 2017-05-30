# Encoding7Bit Class
 

Contains 7 bit encoding functions


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Encoding7Bit<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Encoding7Bit
```

**VB**<br />
``` VB
Public NotInheritable Class Encoding7Bit
```

**C++**<br />
``` C++
public ref class Encoding7Bit abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Encoding7Bit =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Encoding7Bit = function();

Type.createClass(
	'GSF.Encoding7Bit');
```

The Encoding7Bit type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_GetSize">GetSize(UInt32)</a></td><td>
Gets the number of bytes required to write the provided value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_GetSize_1">GetSize(UInt64)</a></td><td>
Gets the number of bytes required to write the provided value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_GetSizeInt15">GetSizeInt15</a></td><td>
Gets the number of bytes required to write the provided value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_Measure15">Measure15(Byte*, Int32)</a></td><td>
Gets the number of bytes for the supplied value in the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_Measure15_1">Measure15(Byte[], Int32)</a></td><td>
Gets the number of bytes for the supplied value in the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_MeasureInt15">MeasureInt15</a></td><td>
Gets the number of bytes for the supplied value in the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_MeasureUInt32">MeasureUInt32(Byte*)</a></td><td>
Gets the number of bytes for the supplied value in the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_MeasureUInt32_1">MeasureUInt32(Byte*, Int32)</a></td><td>
Gets the number of bytes for the supplied value in the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_MeasureUInt32_2">MeasureUInt32(Byte[], Int32)</a></td><td>
Gets the number of bytes for the supplied value in the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_MeasureUInt64">MeasureUInt64(Byte*)</a></td><td>
Gets the number of bytes for the supplied value in the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_MeasureUInt64_1">MeasureUInt64(Byte*, Int32)</a></td><td>
Gets the number of bytes for the supplied value in the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_MeasureUInt64_2">MeasureUInt64(Byte[], Int32)</a></td><td>
Gets the number of bytes for the supplied value in the stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_ReadInt15_2">ReadInt15(Func(Byte))</a></td><td>
Reads a 7-bit encoded uint.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_ReadInt15_3">ReadInt15(Stream)</a></td><td>
Reads a 7-bit encoded uint.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_ReadInt15">ReadInt15(Byte*, Int32)</a></td><td>
Reads a 7-bit encoded uint.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_ReadInt15_1">ReadInt15(Byte[], Int32)</a></td><td>
Reads a 7-bit encoded uint.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_ReadUInt32_2">ReadUInt32(Func(Byte))</a></td><td>
Reads a 7-bit encoded uint.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_ReadUInt32_3">ReadUInt32(Stream)</a></td><td>
Reads a 7-bit encoded uint.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_ReadUInt32">ReadUInt32(Byte*, Int32)</a></td><td>
Reads a 7-bit encoded uint.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_ReadUInt32_1">ReadUInt32(Byte[], Int32)</a></td><td>
Reads a 7-bit encoded uint.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_ReadUInt64_2">ReadUInt64(Func(Byte))</a></td><td>
Reads a 7-bit encoded uint.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_ReadUInt64_3">ReadUInt64(Stream)</a></td><td>
Reads a 7-bit encoded ulong.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_ReadUInt64">ReadUInt64(Byte*, Int32)</a></td><td>
Reads a 7-bit encoded ulong.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_ReadUInt64_1">ReadUInt64(Byte[], Int32)</a></td><td>
Reads a 7-bit encoded ulong.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_Write">Write(Action(Byte), UInt32)</a></td><td>
Writes the 7-bit encoded value to the provided stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_Write_1">Write(Action(Byte), UInt64)</a></td><td>
Writes the 7-bit encoded value to the provided stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_Write_4">Write(Byte*, UInt32)</a></td><td>
Writes the 7-bit encoded value to the provided stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_Write_5">Write(Byte*, UInt64)</a></td><td>
Writes the 7-bit encoded value to the provided stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_Write_2">Write(Byte*, Int32, UInt32)</a></td><td>
Writes the 7-bit encoded value to the provided stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_Write_3">Write(Byte*, Int32, UInt64)</a></td><td>
Writes the 7-bit encoded value to the provided stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_Write_6">Write(Byte[], Int32, UInt32)</a></td><td>
Writes the 7-bit encoded value to the provided stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_Write_7">Write(Byte[], Int32, UInt64)</a></td><td>
Writes the 7-bit encoded value to the provided stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_WriteInt15">WriteInt15(Action(Byte), Int16)</a></td><td>
Writes the 7-bit encoded value to the provided stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_WriteInt15_1">WriteInt15(Byte*, Int16)</a></td><td>
Writes the 7-bit encoded value to the provided stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_WriteInt15_2">WriteInt15(Byte*, Int32, Int16)</a></td><td>
Writes the 7-bit encoded value to the provided stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Encoding7Bit_WriteInt15_3">WriteInt15(Byte[], Int32, Int16)</a></td><td>
Writes the 7-bit encoded value to the provided stream.</td></tr></table>&nbsp;
<a href="#encoding7bit-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />