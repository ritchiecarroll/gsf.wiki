# DeviceStatisticsHelper(*T*).AddToMeasurementsReceived Method 
 

Increases the count of the number of measurements received from the device.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddToMeasurementsReceived(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**VB**<br />
``` VB
Public Sub AddToMeasurementsReceived ( 
	count As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void AddToMeasurementsReceived(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**F#**<br />
``` F#
member AddToMeasurementsReceived : 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function AddToMeasurementsReceived(count);
```


#### Parameters
&nbsp;<dl><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of measurements received from the device since the last time this method was called.</dd></dl>

## Remarks
Call this each time measurements have been received by the device in order to properly track the <a href="P_GSF_TimeSeries_IDevice_MeasurementsReceived">MeasurementsReceived</a> statistic.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1">DeviceStatisticsHelper(T) Class</a><br /><a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics Namespace</a><br />