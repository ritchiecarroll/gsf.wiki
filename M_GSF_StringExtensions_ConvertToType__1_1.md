# StringExtensions.ConvertToType(*T*) Method (String, CultureInfo)
 

Converts this string into the specified type.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T ConvertToType<T>(
	this <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> value,
	<a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a> culture
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ConvertToType(Of T) ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	culture As <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a>
) As T
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
static T ConvertToType(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value, 
	<a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a>^ culture
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ConvertToType : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        culture : <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a> -> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Source string to convert to type.</dd><dt>culture</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">System.Globalization.CultureInfo</a><br /><a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a> to use for the conversion.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> to convert string to.</dd></dl>

#### Return Value
Type: *T*<br /><a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> converted to specified <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>; default value of specified type T if conversion fails.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
This function makes use of a <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a> to convert this <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> to the specified type T, the best way to make sure *value* can be converted back to its original type is to use the same <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a> to convert the original object to a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>; see the <a href="M_GSF_Common_TypeConvertToString">TypeConvertToString(Object)</a> method for an easy way to do this.

## See Also


#### Reference
<a href="T_GSF_StringExtensions">StringExtensions Class</a><br /><a href="Overload_GSF_StringExtensions_ConvertToType">ConvertToType Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />