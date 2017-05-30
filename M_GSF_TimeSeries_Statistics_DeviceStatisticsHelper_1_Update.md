# DeviceStatisticsHelper(*T*).Update Method 
 

Updates the statistics for the number of measurements received and the number of measurements expected in the <a href="T_GSF_TimeSeries_IDevice">IDevice</a> wrapped by this helper.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Update()
```

**VB**<br />
``` VB
Public Sub Update
```

**C++**<br />
``` C++
public:
void Update()
```

**F#**<br />
``` F#
member Update : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function Update();
```


## Remarks
Call this periodically, preferably on a slow timer (e.g., once per second), in order to update the <a href="P_GSF_TimeSeries_IDevice_MeasurementsReceived">MeasurementsReceived</a>, <a href="P_GSF_TimeSeries_IDevice_MeasurementsWithError">MeasurementsWithError</a>, and <a href="P_GSF_TimeSeries_IDevice_MeasurementsExpected">MeasurementsExpected</a> statistics.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1">DeviceStatisticsHelper(T) Class</a><br /><a href="Overload_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_Update">Update Overload</a><br /><a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics Namespace</a><br />