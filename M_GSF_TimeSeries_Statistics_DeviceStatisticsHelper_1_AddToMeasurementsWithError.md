# DeviceStatisticsHelper(*T*).AddToMeasurementsWithError Method 
 

Increases the count of the number of measurements received while the device is reporting errors.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddToMeasurementsWithError(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**VB**<br />
``` VB
Public Sub AddToMeasurementsWithError ( 
	count As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void AddToMeasurementsWithError(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**F#**<br />
``` F#
member AddToMeasurementsWithError : 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function AddToMeasurementsWithError(count);
```


#### Parameters
&nbsp;<dl><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of measurements received while the device is reporting errors since the last time this method was called.</dd></dl>

## Remarks
Call this each time measurements with errors have been received by the device in order to properly track the <a href="P_GSF_TimeSeries_IDevice_MeasurementsWithError">MeasurementsWithError</a> statistic.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1">DeviceStatisticsHelper(T) Class</a><br /><a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics Namespace</a><br />