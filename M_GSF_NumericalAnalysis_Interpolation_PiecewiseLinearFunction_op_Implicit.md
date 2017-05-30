# PiecewiseLinearFunction&nbsp;Implicit Conversion (PiecewiseLinearFunction to Func(Double, Double))
 

Converts the <a href="T_GSF_NumericalAnalysis_Interpolation_PiecewiseLinearFunction">PiecewiseLinearFunction</a> object to a <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func(T, TResult)</a> to start converting values.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static implicit operator <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>, <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>> (
	<a href="T_GSF_NumericalAnalysis_Interpolation_PiecewiseLinearFunction">PiecewiseLinearFunction</a> func
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	func As <a href="T_GSF_NumericalAnalysis_Interpolation_PiecewiseLinearFunction">PiecewiseLinearFunction</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>, <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)
```

**C++**<br />
``` C++
static implicit operator <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>, <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ (
	<a href="T_GSF_NumericalAnalysis_Interpolation_PiecewiseLinearFunction">PiecewiseLinearFunction</a>^ func
)
```

**F#**<br />
``` F#

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>func</dt><dd>Type: <a href="T_GSF_NumericalAnalysis_Interpolation_PiecewiseLinearFunction">GSF.NumericalAnalysis.Interpolation.PiecewiseLinearFunction</a><br />The piecewise linear function to be converted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>, <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)<br />\[Missing <returns> documentation for "M:GSF.NumericalAnalysis.Interpolation.PiecewiseLinearFunction.op_Implicit(GSF.NumericalAnalysis.Interpolation.PiecewiseLinearFunction)~System.Func{System.Double,System.Double}"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>
the size of the domain does not equal the size of the range

- or -

less than two pivot points are defined</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_NumericalAnalysis_Interpolation_PiecewiseLinearFunction">PiecewiseLinearFunction Class</a><br /><a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation Namespace</a><br />