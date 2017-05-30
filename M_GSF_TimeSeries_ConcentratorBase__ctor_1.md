# ConcentratorBase Constructor (Int32, Double, Double)
 

Creates a new <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected ConcentratorBase(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> framesPerSecond,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> lagTime,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> leadTime
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	framesPerSecond As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	lagTime As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	leadTime As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
protected:
ConcentratorBase(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> framesPerSecond, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> lagTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> leadTime
)
```

**F#**<br />
``` F#
new : 
        framesPerSecond : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        lagTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        leadTime : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> ConcentratorBase
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.ConcentratorBase = function(framesPerSecond, lagTime, leadTime);
```


#### Parameters
&nbsp;<dl><dt>framesPerSecond</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of frames to publish per second.</dd><dt>lagTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Past time deviation tolerance, in seconds - this becomes the amount of time to wait before publishing begins.</dd><dt>leadTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Future time deviation tolerance, in seconds - this becomes the tolerated +/- accuracy of the local clock to real-time.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Specified argument is outside of allowed value range (see remarks).</td></tr></table>

## Remarks

*framesPerSecond* must be greater then 0.

*lagTime* must be greater than zero, but can be specified in sub-second intervals (e.g., set to .25 for a quarter-second lag time). Note that this defines time sensitivity to past timestamps.

*leadTime* must be greater than zero, but can be specified in sub-second intervals (e.g., set to .5 for a half-second lead time). Note that this defines time sensitivity to future timestamps.

Concentration will not begin until consumer "Starts" concentrator (i.e., calling <a href="M_GSF_TimeSeries_ConcentratorBase_Start">Start()</a> method or setting `<a href="P_GSF_TimeSeries_ConcentratorBase_Enabled">Enabled</a> = true`).


## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="Overload_GSF_TimeSeries_ConcentratorBase__ctor">ConcentratorBase Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />