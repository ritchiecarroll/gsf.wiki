# Ticks.ToElapsedTimeString Method (Int32, Double)
 

Converts the <a href="T_GSF_Ticks">Ticks</a> value into a textual representation of years, days, hours, minutes and seconds with the specified number of fractional digits.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToElapsedTimeString(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> secondPrecision,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> minimumSubSecondResolution = 0.001
)
```

**VB**<br />
``` VB
Public Function ToElapsedTimeString ( 
	secondPrecision As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	Optional minimumSubSecondResolution As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 0.001
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToElapsedTimeString(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> secondPrecision, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> minimumSubSecondResolution = 0.001
)
```

**F#**<br />
``` F#
member ToElapsedTimeString : 
        secondPrecision : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?minimumSubSecondResolution : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
(* Defaults:
        let _minimumSubSecondResolution = defaultArg minimumSubSecondResolution 0.001
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function ToElapsedTimeString(secondPrecision, minimumSubSecondResolution);
```


#### Parameters
&nbsp;<dl><dt>secondPrecision</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of fractional digits to display for seconds.</dd><dt>minimumSubSecondResolution (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Minimum sub-second resolution to display. Defaults to <a href="F_GSF_Units_SI_Milli">Milli</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string representation of the value of this instance, consisting of the number of years, days, hours, minutes and seconds represented by this value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*minimumSubSecondResolution* is not less than or equal to <a href="F_GSF_Units_SI_Milli">Milli</a> or *minimumSubSecondResolution* is not defined in <a href="P_GSF_Units_SI_Factors">Factors</a> array.</td></tr></table>

## Remarks
Set *secondPrecision* to -1 to suppress seconds display, this will force minimum resolution of time display to minutes.

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="Overload_GSF_Ticks_ToElapsedTimeString">ToElapsedTimeString Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />