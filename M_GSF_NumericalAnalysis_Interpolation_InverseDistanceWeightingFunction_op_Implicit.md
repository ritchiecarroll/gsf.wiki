# InverseDistanceWeightingFunction&nbsp;Implicit Conversion (InverseDistanceWeightingFunction to IDWFunc)
 

Converts the <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a> object to an <a href="T_GSF_NumericalAnalysis_Interpolation_IDWFunc">IDWFunc</a> to start converting values.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static implicit operator <a href="T_GSF_NumericalAnalysis_Interpolation_IDWFunc">IDWFunc</a> (
	<a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a> idwFunction
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	idwFunction As <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a>
) As <a href="T_GSF_NumericalAnalysis_Interpolation_IDWFunc">IDWFunc</a>
```

**C++**<br />
``` C++
static implicit operator <a href="T_GSF_NumericalAnalysis_Interpolation_IDWFunc">IDWFunc</a>^ (
	<a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a>^ idwFunction
)
```

**F#**<br />
``` F#

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>idwFunction</dt><dd>Type: <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">GSF.NumericalAnalysis.Interpolation.InverseDistanceWeightingFunction</a><br />The inverse distance wieghting function to be converted.</dd></dl>

#### Return Value
Type: <a href="T_GSF_NumericalAnalysis_Interpolation_IDWFunc">IDWFunc</a><br />\[Missing <returns> documentation for "M:GSF.NumericalAnalysis.Interpolation.InverseDistanceWeightingFunction.op_Implicit(GSF.NumericalAnalysis.Interpolation.InverseDistanceWeightingFunction)~GSF.NumericalAnalysis.Interpolation.IDWFunc"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>
the number of x-coordinates does not equal the number of y-coordinates

- or -

the number of coordinates does not equal the number of values</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction Class</a><br /><a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation Namespace</a><br />