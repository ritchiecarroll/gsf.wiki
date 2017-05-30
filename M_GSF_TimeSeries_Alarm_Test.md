# Alarm.Test Method 
 

Tests the value of the given measurement to determine whether the alarm should be raised or cleared.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Test(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurement
)
```

**VB**<br />
``` VB
Public Function Test ( 
	measurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Test(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurement
)
```

**F#**<br />
``` F#
member Test : 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function Test(measurement);
```


#### Parameters
&nbsp;<dl><dt>measurement</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br />The measurement whose value is to be tested.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the alarm's state changed; false otherwise

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Alarm">Alarm Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />