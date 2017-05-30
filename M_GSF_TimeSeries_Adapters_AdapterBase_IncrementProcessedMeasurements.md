# AdapterBase.IncrementProcessedMeasurements Method 
 

Safely increments the total processed measurements.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void IncrementProcessedMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> totalAdded
)
```

**VB**<br />
``` VB
Protected Overridable Sub IncrementProcessedMeasurements ( 
	totalAdded As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
)
```

**C++**<br />
``` C++
protected:
virtual void IncrementProcessedMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> totalAdded
)
```

**F#**<br />
``` F#
abstract IncrementProcessedMeasurements : 
        totalAdded : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> unit 
override IncrementProcessedMeasurements : 
        totalAdded : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function IncrementProcessedMeasurements(totalAdded);
```


#### Parameters
&nbsp;<dl><dt>totalAdded</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />\[Missing <param name="totalAdded"/> documentation for "M:GSF.TimeSeries.Adapters.AdapterBase.IncrementProcessedMeasurements(System.Int64)"\]</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />