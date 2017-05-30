# Temperature.Parse Method (String, NumberStyles)
 

Converts the string representation of a number in a specified style to its <a href="T_GSF_Units_Temperature">Temperature</a> equivalent.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Units_Temperature">Temperature</a> Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> s,
	<a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a> style
)
```

**VB**<br />
``` VB
Public Shared Function Parse ( 
	s As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	style As <a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a>
) As <a href="T_GSF_Units_Temperature">Temperature</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Units_Temperature">Temperature</a> Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ s, 
	<a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a> style
)
```

**F#**<br />
``` F#
static member Parse : 
        s : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        style : <a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">NumberStyles</a> -> <a href="T_GSF_Units_Temperature">Temperature</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.Temperature.Parse = function(s, style);
```


#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string containing a number to convert.</dd><dt>style</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4twfbc26" target="_blank">System.Globalization.NumberStyles</a><br />A bitwise combination of System.Globalization.NumberStyles values that indicates the permitted format of s.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Units_Temperature">Temperature</a><br />A <a href="T_GSF_Units_Temperature">Temperature</a> equivalent to the number contained in s.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>style is not a System.Globalization.NumberStyles value. -or- style is not a combination of System.Globalization.NumberStyles.AllowHexSpecifier and System.Globalization.NumberStyles.HexNumber values.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>s is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/41ktf3wy" target="_blank">OverflowException</a></td><td>s represents a number less than <a href="F_GSF_Units_Temperature_MinValue">MinValue</a> or greater than <a href="F_GSF_Units_Temperature_MaxValue">MaxValue</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>s is not in a format compliant with style.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Units_Temperature">Temperature Structure</a><br /><a href="Overload_GSF_Units_Temperature_Parse">Parse Overload</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />