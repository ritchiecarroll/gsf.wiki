# RealTimeSlope Constructor (Int32, Double)
 

Creates a new instance of the real-time slope calculation class.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public RealTimeSlope(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> regressionInterval,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> estimatedRefreshInterval
)
```

**VB**<br />
``` VB
Public Sub New ( 
	regressionInterval As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	estimatedRefreshInterval As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
RealTimeSlope(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> regressionInterval, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> estimatedRefreshInterval
)
```

**F#**<br />
``` F#
new : 
        regressionInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        estimatedRefreshInterval : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> RealTimeSlope
```

**JavaScript**<br />
``` JavaScript
GSF.NumericalAnalysis.RealTimeSlope = function(regressionInterval, estimatedRefreshInterval);
```


#### Parameters
&nbsp;<dl><dt>regressionInterval</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Time span over which to calculate slope.</dd><dt>estimatedRefreshInterval</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Estimated data points per second.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_NumericalAnalysis_RealTimeSlope">RealTimeSlope Class</a><br /><a href="Overload_GSF_NumericalAnalysis_RealTimeSlope__ctor">RealTimeSlope Overload</a><br /><a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis Namespace</a><br />