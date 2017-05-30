# BitExtensions.SetMaskedValue Method (Int64, Int64, Int64)
 

Returns value after setting a new *value* for the bits specified by the *bitmask*.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> SetMaskedValue(
	this <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> bitmask,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> value
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function SetMaskedValue ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	bitmask As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> SetMaskedValue(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> source, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> bitmask, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> value
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member SetMaskedValue : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        bitmask : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitExtensions.SetMaskedValue = function(source, bitmask, value);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Value source.</dd><dt>bitmask</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Bit-mask of the bits involved.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />New value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br /><a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_BitExtensions">BitExtensions Class</a><br /><a href="Overload_GSF_BitExtensions_SetMaskedValue">SetMaskedValue Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />