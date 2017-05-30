# DataPublisher.UpdateLatencyStatistics Method 
 

Updates latency statistics based on the collection of latencies passed into the method.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void UpdateLatencyStatistics(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a>> latencies
)
```

**VB**<br />
``` VB
Protected Overridable Sub UpdateLatencyStatistics ( 
	latencies As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>)
)
```

**C++**<br />
``` C++
protected:
virtual void UpdateLatencyStatistics(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a>>^ latencies
)
```

**F#**<br />
``` F#
abstract UpdateLatencyStatistics : 
        latencies : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a>> -> unit 
override UpdateLatencyStatistics : 
        latencies : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function UpdateLatencyStatistics(latencies);
```


#### Parameters
&nbsp;<dl><dt>latencies</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>)<br />The latencies of the measurements sent by the publisher.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />