# Ticks.ToString Method (String, IFormatProvider)
 

Converts the <a href="T_GSF_Ticks">Ticks</a> value to its equivalent string representation, using specified format and culture-specific <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> format information.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> format,
	<a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> provider
)
```

**VB**<br />
``` VB
Public Function ToString ( 
	format As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	provider As <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ format, 
	<a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a>^ provider
) sealed
```

**F#**<br />
``` F#
abstract ToString : 
        format : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        provider : <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
override ToString : 
        format : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        provider : <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
```

**JavaScript**<br />
``` JavaScript
function ToString(format, provider);
```


#### Parameters
&nbsp;<dl><dt>format</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A format specification.</dd><dt>provider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">System.IFormatProvider</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> that supplies culture-specific formatting information.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string representation of the value of this instance as specified by format and provider.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/bhf180ey" target="_blank">IFormattable.ToString(String, IFormatProvider)</a><br />

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="Overload_GSF_Ticks_ToString">ToString Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />