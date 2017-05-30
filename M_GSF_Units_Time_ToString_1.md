# Time.ToString Method (IFormatProvider)
 

Converts the numeric value of this instance to its equivalent string representation using the specified culture-specific format information.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToString(
	<a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> provider
)
```

**VB**<br />
``` VB
Public Function ToString ( 
	provider As <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToString(
	<a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a>^ provider
) sealed
```

**F#**<br />
``` F#
abstract ToString : 
        provider : <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
override ToString : 
        provider : <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
```

**JavaScript**<br />
``` JavaScript
function ToString(provider);
```


#### Parameters
&nbsp;<dl><dt>provider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">System.IFormatProvider</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/efh2ww9y" target="_blank">IFormatProvider</a> that supplies culture-specific formatting information.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string representation of the value of this instance as specified by provider.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/3wdzy3ae" target="_blank">IConvertible.ToString(IFormatProvider)</a><br />

## Remarks
Note that this ToString overload matches <a href="http://msdn2.microsoft.com/en-us/library/shxtf045" target="_blank">ToString(IFormatProvider)</a>, use <a href="M_GSF_Units_Time_ToString_2">ToString(Int32, Double)</a> to convert <a href="T_GSF_Units_Time">Time</a> value into a textual representation of years, days, hours, minutes and seconds.

## See Also


#### Reference
<a href="T_GSF_Units_Time">Time Structure</a><br /><a href="Overload_GSF_Units_Time_ToString">ToString Overload</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />