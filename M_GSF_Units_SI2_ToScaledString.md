# SI2.ToScaledString Method (Int64, Int32, String, String[], Int64, Int64)
 

Turns the given number of units (e.g., bytes) into a textual representation with an appropriate unit scaling and common named representation (e.g., KB, MB, GB, TB, etc.).

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToScaledString(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> totalUnits,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> decimalPlaces,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> unitName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] symbolNames = null,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> minimumFactor = 1024,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> maximumFactor = 1152921504606846976
)
```

**VB**<br />
``` VB
Public Shared Function ToScaledString ( 
	totalUnits As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	decimalPlaces As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	unitName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional symbolNames As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>() = Nothing,
	Optional minimumFactor As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a> = 1024,
	Optional maximumFactor As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a> = 1152921504606846976
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToScaledString(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> totalUnits, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> decimalPlaces, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ unitName, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ symbolNames = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> minimumFactor = 1024, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> maximumFactor = 1152921504606846976
)
```

**F#**<br />
``` F#
static member ToScaledString : 
        totalUnits : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        decimalPlaces : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        unitName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?symbolNames : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] * 
        ?minimumFactor : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        ?maximumFactor : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> 
(* Defaults:
        let _symbolNames = defaultArg symbolNames null
        let _minimumFactor = defaultArg minimumFactor 1024
        let _maximumFactor = defaultArg maximumFactor 1152921504606846976
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.SI2.ToScaledString = function(totalUnits, decimalPlaces, unitName, symbolNames, minimumFactor, maximumFactor);
```


#### Parameters
&nbsp;<dl><dt>totalUnits</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Total units to represent textually.</dd><dt>decimalPlaces</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of decimal places to display.</dd><dt>unitName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of unit display (e.g., you could use "B" for bytes).</dd><dt>symbolNames (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Optional SI factor symbol or name array to use during textual conversion, defaults to <a href="P_GSF_Units_SI2_Symbols">Symbols</a>.</dd><dt>minimumFactor (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Optional minimum SI factor. Defaults to <a href="F_GSF_Units_SI2_Kilo">Kilo</a>.</dd><dt>maximumFactor (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Optional maximum SI factor. Defaults to <a href="F_GSF_Units_SI2_Exa">Exa</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> representation of the number of units.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*decimalPlaces* cannot be negative.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*minimumFactor* or *maximumFactor* is not defined in <a href="P_GSF_Units_SI2_Factors">Factors</a> array.</td></tr></table>

## Remarks
The *symbolNames* array needs one string entry for each defined SI item ordered from least (<a href="F_GSF_Units_SI2_Kilo">Kilo</a>) to greatest (<a href="F_GSF_Units_SI2_Exa">Exa</a>), see <a href="P_GSF_Units_SI2_Names">Names</a> or <a href="P_GSF_Units_SI2_Symbols">Symbols</a> arrays for examples.

## See Also


#### Reference
<a href="T_GSF_Units_SI2">SI2 Class</a><br /><a href="Overload_GSF_Units_SI2_ToScaledString">ToScaledString Overload</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />