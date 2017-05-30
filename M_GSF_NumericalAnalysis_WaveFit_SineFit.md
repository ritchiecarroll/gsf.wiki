# WaveFit.SineFit Method 
 

Uses least squares linear regression to calculate the best fit sine wave for the given data.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_NumericalAnalysis_SineWave">SineWave</a> SineFit(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>[] yValues,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>[] tValues,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> frequency
)
```

**VB**<br />
``` VB
Public Shared Function SineFit ( 
	yValues As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>(),
	tValues As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>(),
	frequency As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="T_GSF_NumericalAnalysis_SineWave">SineWave</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_NumericalAnalysis_SineWave">SineWave</a> SineFit(
	array<<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ yValues, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ tValues, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> frequency
)
```

**F#**<br />
``` F#
static member SineFit : 
        yValues : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>[] * 
        tValues : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>[] * 
        frequency : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="T_GSF_NumericalAnalysis_SineWave">SineWave</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.NumericalAnalysis.WaveFit.SineFit = function(yValues, tValues, frequency);
```


#### Parameters
&nbsp;<dl><dt>yValues</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />The y values of the data points.</dd><dt>tValues</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />The time values of the data points, in seconds.</dd><dt>frequency</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The frequency of the sine wave, in Hz.</dd></dl>

#### Return Value
Type: <a href="T_GSF_NumericalAnalysis_SineWave">SineWave</a><br />A <a href="T_GSF_NumericalAnalysis_SineWave">SineWave</a> approximated from the given data points.

## See Also


#### Reference
<a href="T_GSF_NumericalAnalysis_WaveFit">WaveFit Class</a><br /><a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis Namespace</a><br />