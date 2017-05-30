# UInt24.Parse Method (String, NumberStyles, IFormatProvider)
 

Converts the string representation of a number in a specified style and culture-specific format to its 24-bit unsigned integer equivalent.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_UInt24">UInt24</a> Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> s,
	<a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a> style,
	<a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> provider
)
```

**VB**<br />
``` VB
Public Shared Function Parse ( 
	s As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	style As <a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a>,
	provider As <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a>
) As <a href="T_GSF_UInt24">UInt24</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_UInt24">UInt24</a> Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ s, 
	<a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a> style, 
	<a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a>^ provider
)
```

**F#**<br />
``` F#
static member Parse : 
        s : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        style : <a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a> * 
        provider : <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> -> <a href="T_GSF_UInt24">UInt24</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.UInt24.Parse = function(s, style, provider);
```


#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string containing a number to convert.</dd><dt>style</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">System.Globalization.NumberStyles</a><br />A bitwise combination of System.Globalization.NumberStyles values that indicates the permitted format of s. A typical value to specify is System.Globalization.NumberStyles.Integer.</dd><dt>provider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">System.IFormatProvider</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> that supplies culture-specific formatting information about s.</dd></dl>

#### Return Value
Type: <a href="T_GSF_UInt24">UInt24</a><br />A 24-bit unsigned integer equivalent to the number contained in s.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>style is not a System.Globalization.NumberStyles value. -or- style is not a combination of System.Globalization.NumberStyles.AllowHexSpecifier and System.Globalization.NumberStyles.HexNumber values.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>s is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/41ktf3wy" target="_blank">OverflowException</a></td><td>s represents a number less than UInt24.MinValue or greater than UInt24.MaxValue.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>s is not in a format compliant with style.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_UInt24">UInt24 Structure</a><br /><a href="Overload_GSF_UInt24_Parse">Parse Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />