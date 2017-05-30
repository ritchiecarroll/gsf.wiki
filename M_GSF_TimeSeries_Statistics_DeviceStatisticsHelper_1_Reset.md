# DeviceStatisticsHelper(*T*).Reset Method 
 

Resets the member variables used to track statistics for the device wrapped by this helper.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Reset()
```

**VB**<br />
``` VB
Public Sub Reset
```

**C++**<br />
``` C++
public:
void Reset()
```

**F#**<br />
``` F#
member Reset : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function Reset();
```


## Remarks
Call this when the connection to a device has been reset to mark a starting point for statistics gathering. Since the <a href="M_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_Update_1">Update(Int64)</a> method keeps track of the time it was last called, it is necessary to call this method during long periods of downtime where Update was not being called in order to avoid momentary, unexpectedly large values to be calculated for measurements expected.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1">DeviceStatisticsHelper(T) Class</a><br /><a href="Overload_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_Reset">Reset Overload</a><br /><a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics Namespace</a><br />