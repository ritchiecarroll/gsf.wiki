# Temperature.Parse Method (String, IFormatProvider)
 

Converts the string representation of a number in a specified culture-specific format to its <a href="T_GSF_Units_Temperature">Temperature</a> equivalent.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Units_Temperature">Temperature</a> Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> s,
	<a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> provider
)
```

**VB**<br />
``` VB
Public Shared Function Parse ( 
	s As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	provider As <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a>
) As <a href="T_GSF_Units_Temperature">Temperature</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Units_Temperature">Temperature</a> Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ s, 
	<a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a>^ provider
)
```

**F#**<br />
``` F#
static member Parse : 
        s : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        provider : <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> -> <a href="T_GSF_Units_Temperature">Temperature</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.Temperature.Parse = function(s, provider);
```


#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string containing a number to convert.</dd><dt>provider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">System.IFormatProvider</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> that supplies culture-specific formatting information about s.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Units_Temperature">Temperature</a><br />A <a href="T_GSF_Units_Temperature">Temperature</a> equivalent to the number contained in s.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>s is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/41ktf3wy" target="_blank">OverflowException</a></td><td>s represents a number less than <a href="F_GSF_Units_Temperature_MinValue">MinValue</a> or greater than <a href="F_GSF_Units_Temperature_MaxValue">MaxValue</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>s is not in the correct format.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Units_Temperature">Temperature Structure</a><br /><a href="Overload_GSF_Units_Temperature_Parse">Parse Overload</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />