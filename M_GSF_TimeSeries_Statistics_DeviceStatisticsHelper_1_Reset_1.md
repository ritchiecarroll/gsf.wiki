# DeviceStatisticsHelper(*T*).Reset Method (Int64)
 

Resets the member variables used to track statistics for the device wrapped by this helper.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Reset(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> nowTicks
)
```

**VB**<br />
``` VB
Public Sub Reset ( 
	nowTicks As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
)
```

**C++**<br />
``` C++
public:
void Reset(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> nowTicks
)
```

**F#**<br />
``` F#
member Reset : 
        nowTicks : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Reset(nowTicks);
```


#### Parameters
&nbsp;<dl><dt>nowTicks</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The current time, in ticks.</dd></dl>

## Remarks
Call this when the connection to a device has been reset to mark a starting point for statistics gathering. Since the <a href="M_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_Update_1">Update(Int64)</a> method keeps track of the time it was last called, it is necessary to call this method during long periods of downtime where Update was not being called in order to avoid momentary, unexpectedly large values to be calculated for measurements expected. This method is preferred when tracking statistics for multiple <a href="T_GSF_TimeSeries_IDevice">IDevice</a>s to reduce the number of calls to <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1">DeviceStatisticsHelper(T) Class</a><br /><a href="Overload_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_Reset">Reset Overload</a><br /><a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics Namespace</a><br />