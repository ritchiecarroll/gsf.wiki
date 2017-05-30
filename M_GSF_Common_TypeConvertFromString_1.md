# Common.TypeConvertFromString Method (String, Type, CultureInfo)
 

Converts this string into the specified type.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> TypeConvertFromString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> value,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> type,
	<a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a> culture
)
```

**VB**<br />
``` VB
Public Shared Function TypeConvertFromString ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	type As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	culture As <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ TypeConvertFromString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ type, 
	<a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a>^ culture
)
```

**F#**<br />
``` F#
static member TypeConvertFromString : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        type : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        culture : <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Common.TypeConvertFromString = function(value, type, culture);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Source string to convert to type.</dd><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br /><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> to convert string to.</dd><dt>culture</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">System.Globalization.CultureInfo</a><br /><a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a> to use for the conversion.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br /><a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> converted to specified <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>; default value of specified type if conversion fails.

## Remarks

This function makes use of a <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a> to convert *value* to the specified *type*, the best way to make sure *value* can be converted back to its original type is to use the same <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a> to convert the original object to a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>; see the <a href="M_GSF_Common_TypeConvertToString">TypeConvertToString(Object)</a> method for an easy way to do this.

This function varies from <a href="M_GSF_StringExtensions_ConvertToType__1_1">ConvertToType(T)(String, CultureInfo)</a> in that it will use the default value for the *type* parameter if *value* is empty or `null`.


## See Also


#### Reference
<a href="T_GSF_Common">Common Class</a><br /><a href="Overload_GSF_Common_TypeConvertFromString">TypeConvertFromString Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />