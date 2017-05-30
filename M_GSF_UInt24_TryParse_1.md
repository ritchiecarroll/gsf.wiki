# UInt24.TryParse Method (String, NumberStyles, IFormatProvider, UInt24)
 

Converts the string representation of a number in a specified style and culture-specific format to its 24-bit unsigned integer equivalent. A return value indicates whether the conversion succeeded or failed.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryParse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> s,
	<a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a> style,
	<a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> provider,
	out <a href="T_GSF_UInt24">UInt24</a> result
)
```

**VB**<br />
``` VB
Public Shared Function TryParse ( 
	s As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	style As <a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a>,
	provider As <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef result As <a href="T_GSF_UInt24">UInt24</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryParse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ s, 
	<a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a> style, 
	<a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a>^ provider, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_UInt24">UInt24</a>% result
)
```

**F#**<br />
``` F#
static member TryParse : 
        s : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        style : <a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a> * 
        provider : <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> * 
        result : <a href="T_GSF_UInt24">UInt24</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.UInt24.TryParse = function(s, style, provider, result);
```


#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string containing a number to convert.</dd><dt>style</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">System.Globalization.NumberStyles</a><br />A bitwise combination of System.Globalization.NumberStyles values that indicates the permitted format of s. A typical value to specify is System.Globalization.NumberStyles.Integer.</dd><dt>provider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">System.IFormatProvider</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> object that supplies culture-specific formatting information about s.</dd><dt>result</dt><dd>Type: <a href="T_GSF_UInt24">GSF.UInt24</a><br />When this method returns, contains the 24-bit unsigned integer value equivalent to the number contained in s, if the conversion succeeded, or zero if the conversion failed. The conversion fails if the s parameter is null, is not in a format compliant with style, or represents a number less than UInt24.MinValue or greater than UInt24.MaxValue. This parameter is passed uninitialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if s was converted successfully; otherwise, false.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>style is not a System.Globalization.NumberStyles value. -or- style is not a combination of System.Globalization.NumberStyles.AllowHexSpecifier and System.Globalization.NumberStyles.HexNumber values.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_UInt24">UInt24 Structure</a><br /><a href="Overload_GSF_UInt24_TryParse">TryParse Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />