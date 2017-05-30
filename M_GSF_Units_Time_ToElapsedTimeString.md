# Time.ToElapsedTimeString Method 
 

Converts total *seconds* into a textual representation of years, days, hours, minutes and seconds with the specified number of fractional digits given string array of time names.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToElapsedTimeString(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> seconds,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> secondPrecision,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] timeNames = null,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> minimumSubSecondResolution = 0.001
)
```

**VB**<br />
``` VB
Public Shared Function ToElapsedTimeString ( 
	seconds As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	secondPrecision As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	Optional timeNames As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>() = Nothing,
	Optional minimumSubSecondResolution As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 0.001
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToElapsedTimeString(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> seconds, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> secondPrecision, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ timeNames = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> minimumSubSecondResolution = 0.001
)
```

**F#**<br />
``` F#
static member ToElapsedTimeString : 
        seconds : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        secondPrecision : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?timeNames : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] * 
        ?minimumSubSecondResolution : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
(* Defaults:
        let _timeNames = defaultArg timeNames null
        let _minimumSubSecondResolution = defaultArg minimumSubSecondResolution 0.001
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.Time.ToElapsedTimeString = function(seconds, secondPrecision, timeNames, minimumSubSecondResolution);
```


#### Parameters
&nbsp;<dl><dt>seconds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Seconds to convert to elapsed time.</dd><dt>secondPrecision</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of fractional digits to display for seconds.</dd><dt>timeNames (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Time names array to use during textual conversion.</dd><dt>minimumSubSecondResolution (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Minimum sub-second resolution to display. Defaults to <a href="F_GSF_Units_SI_Milli">Milli</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The string representation of the value of this instance, consisting of the number of years, days, hours, minutes and seconds represented by this value.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*minimumSubSecondResolution* is not less than or equal to <a href="F_GSF_Units_SI_Milli">Milli</a> or *minimumSubSecondResolution* is not defined in <a href="P_GSF_Units_SI_Factors">Factors</a> array.</td></tr></table>

## Remarks

Set *secondPrecision* to -1 to suppress seconds display, this will force minimum resolution of time display to minutes.

*timeNames* array needs one string entry for each of the following names:<br /> " year", " years", " day", " days", " hour", " hours", " minute", " minutes", " second", " seconds", "less than ".


## See Also


#### Reference
<a href="T_GSF_Units_Time">Time Structure</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />