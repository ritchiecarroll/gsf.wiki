# Word Class
 

Represents functions and extensions related to 16-bit words, 32-bit double-words and 64-bit quad-words.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Word<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Word
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class Word
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class Word abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type Word =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Word = function();

Type.createClass(
	'GSF.Word');
```

The Word type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_AlignDoubleWord">AlignDoubleWord(Int32)</a></td><td>
Aligns double-word value on a 32-bit boundary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_AlignDoubleWord_1">AlignDoubleWord(UInt32)</a></td><td>
Aligns double-word value on a 32-bit boundary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_AlignQuadWord">AlignQuadWord(Int64)</a></td><td>
Aligns quad-word value on a 64-bit boundary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_AlignQuadWord_1">AlignQuadWord(UInt64)</a></td><td>
Aligns quad-word value on a 64-bit boundary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_AlignWord">AlignWord(Int16)</a></td><td>
Aligns word value on a 16-bit boundary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_AlignWord_1">AlignWord(UInt16)</a></td><td>
Aligns word value on a 16-bit boundary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_HighByte">HighByte</a></td><td>
Returns the high-byte from an unsigned word (UInt16).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_HighDoubleWord">HighDoubleWord</a></td><td>
Returns the unsigned high-double-word (UInt32) from an unsigned quad-word (UInt64).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_HighNibble">HighNibble</a></td><td>
Returns the high-nibble (high 4-bits) from a byte.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_HighWord">HighWord</a></td><td>
Returns the unsigned high-word (UInt16) from an unsigned double-word (UInt32).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_LowByte">LowByte</a></td><td>
Returns the low-byte from an unsigned word (UInt16).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_LowDoubleWord">LowDoubleWord</a></td><td>
Returns the unsigned low-double-word (UInt32) from an unsigned quad-word (UInt64).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_LowNibble">LowNibble</a></td><td>
Returns the low-nibble (low 4-bits) from a byte.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_LowWord">LowWord</a></td><td>
Returns the unsigned low-word (UInt16) from an unsigned double-word (UInt32).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_MakeDoubleWord">MakeDoubleWord</a></td><td>
Makes an unsigned double-word (UInt32) from two unsigned words (UInt16).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_MakeQuadWord">MakeQuadWord</a></td><td>
Makes an unsigned quad-word (UInt64) from two unsigned double-words (UInt32).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Word_MakeWord">MakeWord</a></td><td>
Makes an unsigned word (UInt16) from two bytes.</td></tr></table>&nbsp;
<a href="#word-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />