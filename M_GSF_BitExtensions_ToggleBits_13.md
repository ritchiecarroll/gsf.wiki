# BitExtensions.ToggleBits Method (SByte, SByte)
 

Returns value with specified *bits* toggled.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">sbyte</a> ToggleBits(
	this <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">sbyte</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">sbyte</a> bits
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ToggleBits ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">SByte</a>,
	bits As <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">SByte</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">SByte</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">signed char</a> ToggleBits(
	<a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">signed char</a> source, 
	<a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">signed char</a> bits
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ToggleBits : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">sbyte</a> * 
        bits : <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">sbyte</a> -> <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">sbyte</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitExtensions.ToggleBits = function(source, bits);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">System.SByte</a><br />Value source.</dd><dt>bits</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">System.SByte</a><br />Bit-mask of the bits to toggle.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">SByte</a><br /><a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">SByte</a> value with specified *bits* toggled.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/f71b253d" target="_blank">SByte</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_BitExtensions">BitExtensions Class</a><br /><a href="Overload_GSF_BitExtensions_ToggleBits">ToggleBits Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />