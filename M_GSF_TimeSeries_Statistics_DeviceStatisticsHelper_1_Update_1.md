# DeviceStatisticsHelper(*T*).Update Method (Int64)
 

Updates the statistics for the number of measurements received and the number of measurements expected in the <a href="T_GSF_TimeSeries_IDevice">IDevice</a> wrapped by this helper.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Update(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> nowTicks
)
```

**VB**<br />
``` VB
Public Sub Update ( 
	nowTicks As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
)
```

**C++**<br />
``` C++
public:
void Update(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> nowTicks
)
```

**F#**<br />
``` F#
member Update : 
        nowTicks : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Update(nowTicks);
```


#### Parameters
&nbsp;<dl><dt>nowTicks</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The current time, in ticks.</dd></dl>

## Remarks
Call this periodically, preferably on a slow timer (e.g., once per second), in order to update the <a href="P_GSF_TimeSeries_IDevice_MeasurementsReceived">MeasurementsReceived</a>, <a href="P_GSF_TimeSeries_IDevice_MeasurementsWithError">MeasurementsWithError</a>, and <a href="P_GSF_TimeSeries_IDevice_MeasurementsExpected">MeasurementsExpected</a> statistics. This method is preferred when tracking statistics for multiple <a href="T_GSF_TimeSeries_IDevice">IDevice</a>s to reduce the number of calls to <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1">DeviceStatisticsHelper(T) Class</a><br /><a href="Overload_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_Update">Update Overload</a><br /><a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics Namespace</a><br />