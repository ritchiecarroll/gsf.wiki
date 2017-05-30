# Word.HighByte Method 
 

Returns the high-byte from an unsigned word (UInt16).

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> HighByte(
	this <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> word
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function HighByte ( 
	word As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> HighByte(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> word
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member HighByte : 
        word : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Word.HighByte = function(word);
```


#### Parameters
&nbsp;<dl><dt>word</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />2-byte, 16-bit unsigned integer value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a><br />The high-order byte of the specified 16-bit unsigned integer value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
On little-endian architectures (e.g., Intel platforms), this will be the byte value whose in-memory representation is the same as the right-most, most-significant-byte of the integer value.

## See Also


#### Reference
<a href="T_GSF_Word">Word Class</a><br /><a href="N_GSF">GSF Namespace</a><br />