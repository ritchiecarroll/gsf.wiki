# SI.ToScaledString Method (Double, String, String, Double, Double)
 

Turns the given number of units into a textual representation with an appropriate unit scaling.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToScaledString(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> totalUnits,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> format,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> unitName,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> minimumFactor = 1E-24,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> maximumFactor = 1E+24
)
```

**VB**<br />
``` VB
Public Shared Function ToScaledString ( 
	totalUnits As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	format As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	unitName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional minimumFactor As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 1E-24,
	Optional maximumFactor As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 1E+24
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToScaledString(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> totalUnits, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ format, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ unitName, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> minimumFactor = 1E-24, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> maximumFactor = 1E+24
)
```

**F#**<br />
``` F#
static member ToScaledString : 
        totalUnits : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        format : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        unitName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?minimumFactor : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?maximumFactor : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
(* Defaults:
        let _minimumFactor = defaultArg minimumFactor 1E-24
        let _maximumFactor = defaultArg maximumFactor 1E+24
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.SI.ToScaledString = function(totalUnits, format, unitName, minimumFactor, maximumFactor);
```


#### Parameters
&nbsp;<dl><dt>totalUnits</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Total units to represent textually.</dd><dt>format</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A numeric string format for scaled *totalUnits*.</dd><dt>unitName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of unit display (e.g., you could use "m/h" for meters per hour).</dd><dt>minimumFactor (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Optional minimum SI factor. Defaults to <a href="F_GSF_Units_SI_Yocto">Yocto</a>.</dd><dt>maximumFactor (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Optional maximum SI factor. Defaults to <a href="F_GSF_Units_SI_Yotta">Yotta</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> representation of the number of units.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*minimumFactor* or *maximumFactor* is not defined in <a href="P_GSF_Units_SI_Factors">Factors</a> array.</td></tr></table>

## Remarks
<a href="P_GSF_Units_SI_Symbols">Symbols</a> array is used for displaying SI symbol prefix for *unitName*.

## See Also


#### Reference
<a href="T_GSF_Units_SI">SI Class</a><br /><a href="Overload_GSF_Units_SI_ToScaledString">ToScaledString Overload</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />