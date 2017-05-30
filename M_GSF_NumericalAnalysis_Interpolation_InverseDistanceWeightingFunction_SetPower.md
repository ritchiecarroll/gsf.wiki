# InverseDistanceWeightingFunction.SetPower Method 
 

Sets the power applied to the inverse distance to control the speed of value's decay.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a> SetPower(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> power
)
```

**VB**<br />
``` VB
Public Function SetPower ( 
	power As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a>^ SetPower(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> power
)
```

**F#**<br />
``` F#
member SetPower : 
        power : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a> 

```

**JavaScript**<br />
``` JavaScript
function SetPower(power);
```


#### Parameters
&nbsp;<dl><dt>power</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The power applied to the inverse of the distance.</dd></dl>

#### Return Value
Type: <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a><br />A reference to the inverse distance weighting function.

## Remarks
Larger values increase the speed of decay such that a known value affects a smaller area.

## See Also


#### Reference
<a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction Class</a><br /><a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation Namespace</a><br />