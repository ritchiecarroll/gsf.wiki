# Temperature.TryParse Method (String, NumberStyles, IFormatProvider, Temperature)
 

Converts the string representation of a number in a specified style and culture-specific format to its <a href="T_GSF_Units_Temperature">Temperature</a> equivalent. A return value indicates whether the conversion succeeded or failed.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryParse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> s,
	<a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a> style,
	<a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> provider,
	out <a href="T_GSF_Units_Temperature">Temperature</a> result
)
```

**VB**<br />
``` VB
Public Shared Function TryParse ( 
	s As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	style As <a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a>,
	provider As <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef result As <a href="T_GSF_Units_Temperature">Temperature</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryParse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ s, 
	<a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a> style, 
	<a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a>^ provider, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_Units_Temperature">Temperature</a>% result
)
```

**F#**<br />
``` F#
static member TryParse : 
        s : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        style : <a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a> * 
        provider : <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> * 
        result : <a href="T_GSF_Units_Temperature">Temperature</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.Temperature.TryParse = function(s, style, provider, result);
```


#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string containing a number to convert.</dd><dt>style</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">System.Globalization.NumberStyles</a><br />A bitwise combination of System.Globalization.NumberStyles values that indicates the permitted format of s.</dd><dt>provider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">System.IFormatProvider</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> object that supplies culture-specific formatting information about s.</dd><dt>result</dt><dd>Type: <a href="T_GSF_Units_Temperature">GSF.Units.Temperature</a><br />When this method returns, contains the <a href="T_GSF_Units_Temperature">Temperature</a> value equivalent to the number contained in s, if the conversion succeeded, or zero if the conversion failed. The conversion fails if the s parameter is null, is not in a format compliant with style, or represents a number less than <a href="F_GSF_Units_Temperature_MinValue">MinValue</a> or greater than <a href="F_GSF_Units_Temperature_MaxValue">MaxValue</a>. This parameter is passed uninitialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if s was converted successfully; otherwise, false.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>style is not a System.Globalization.NumberStyles value. -or- style is not a combination of System.Globalization.NumberStyles.AllowHexSpecifier and System.Globalization.NumberStyles.HexNumber values.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Units_Temperature">Temperature Structure</a><br /><a href="Overload_GSF_Units_Temperature_TryParse">TryParse Overload</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />