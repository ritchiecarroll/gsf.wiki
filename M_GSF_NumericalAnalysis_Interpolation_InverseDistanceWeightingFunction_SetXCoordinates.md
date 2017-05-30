# InverseDistanceWeightingFunction.SetXCoordinates Method 
 

Sets the collection of x-coordinates of points at which the values are known.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a> SetXCoordinates(
	params <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>[] xCoordinates
)
```

**VB**<br />
``` VB
Public Function SetXCoordinates ( 
	ParamArray xCoordinates As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>()
) As <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a>^ SetXCoordinates(
	... array<<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ xCoordinates
)
```

**F#**<br />
``` F#
member SetXCoordinates : 
        xCoordinates : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>[] -> <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a> 

```

**JavaScript**<br />
``` JavaScript
function SetXCoordinates(... xCoordinates);
```


#### Parameters
&nbsp;<dl><dt>xCoordinates</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />The x-coordinates of points at which the values are known.</dd></dl>

#### Return Value
Type: <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a><br />A reference to the inverse distance weighting function.

## See Also


#### Reference
<a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction Class</a><br /><a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation Namespace</a><br />