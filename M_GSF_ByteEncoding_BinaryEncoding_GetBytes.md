# ByteEncoding.BinaryEncoding.GetBytes Method (String, Char)
 

Decodes given string back into a byte buffer.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] GetBytes(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> binaryData,
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> spacingCharacter
)
```

**VB**<br />
``` VB
Public Overrides Function GetBytes ( 
	binaryData As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	spacingCharacter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
public:
virtual array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ GetBytes(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ binaryData, 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> spacingCharacter
) override
```

**F#**<br />
``` F#
abstract GetBytes : 
        binaryData : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        spacingCharacter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 
override GetBytes : 
        binaryData : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        spacingCharacter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 
```

**JavaScript**<br />
``` JavaScript
function GetBytes(binaryData, spacingCharacter);
```


#### Parameters
&nbsp;<dl><dt>binaryData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Encoded binary data string to decode.</dd><dt>spacingCharacter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Original spacing character that was inserted between encoded bytes.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />Decoded bytes.

## See Also


#### Reference
<a href="T_GSF_ByteEncoding_BinaryEncoding">ByteEncoding.BinaryEncoding Class</a><br /><a href="Overload_GSF_ByteEncoding_BinaryEncoding_GetBytes">GetBytes Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />