# InverseDistanceWeightingFunction.SetDistanceFunction Method 
 

Sets the function to be used to calculate the distance between two points.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a> SetDistanceFunction(
	<a href="T_GSF_NumericalAnalysis_Interpolation_DistanceFunc">DistanceFunc</a> distanceFunction
)
```

**VB**<br />
``` VB
Public Function SetDistanceFunction ( 
	distanceFunction As <a href="T_GSF_NumericalAnalysis_Interpolation_DistanceFunc">DistanceFunc</a>
) As <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a>^ SetDistanceFunction(
	<a href="T_GSF_NumericalAnalysis_Interpolation_DistanceFunc">DistanceFunc</a>^ distanceFunction
)
```

**F#**<br />
``` F#
member SetDistanceFunction : 
        distanceFunction : <a href="T_GSF_NumericalAnalysis_Interpolation_DistanceFunc">DistanceFunc</a> -> <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a> 

```

**JavaScript**<br />
``` JavaScript
function SetDistanceFunction(distanceFunction);
```


#### Parameters
&nbsp;<dl><dt>distanceFunction</dt><dd>Type: <a href="T_GSF_NumericalAnalysis_Interpolation_DistanceFunc">GSF.NumericalAnalysis.Interpolation.DistanceFunc</a><br />The function used to calculate distance between two points.</dd></dl>

#### Return Value
Type: <a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction</a><br />A reference to the inverse distance weighting function.

## See Also


#### Reference
<a href="T_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction">InverseDistanceWeightingFunction Class</a><br /><a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation Namespace</a><br />