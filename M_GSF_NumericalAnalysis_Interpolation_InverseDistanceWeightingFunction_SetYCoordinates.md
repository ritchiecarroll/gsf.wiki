# InverseDistanceWeightingFunction.SetYCoordinates Method 
 

Sets the collection of y-coordinates of points at which the values are known.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a> SetYCoordinates(
	params <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>[] yCoordinates
)
```

**VB**<br />
``` VB
Public Function SetYCoordinates ( 
	ParamArray yCoordinates As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>()
) As <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a>^ SetYCoordinates(
	... array<<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ yCoordinates
)
```

**F#**<br />
``` F#
member SetYCoordinates : 
        yCoordinates : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>[] -> <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a> 

```

**JavaScript**<br />
``` JavaScript
function SetYCoordinates(... yCoordinates);
```


#### Parameters
&nbsp;<dl><dt>yCoordinates</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />The y-coordinates of points at which the values are known.</dd></dl>

#### Return Value
Type: <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a><br />A reference to the inverse distance weighting function.

## See Also


#### Reference
<a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction Class</a><br /><a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation Namespace</a><br />