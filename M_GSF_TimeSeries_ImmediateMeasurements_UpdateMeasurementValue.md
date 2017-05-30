# ImmediateMeasurements.UpdateMeasurementValue Method 
 

Store new measurement.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void UpdateMeasurementValue(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> newMeasurement
)
```

**VB**<br />
``` VB
Public Sub UpdateMeasurementValue ( 
	newMeasurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>
)
```

**C++**<br />
``` C++
public:
void UpdateMeasurementValue(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ newMeasurement
)
```

**F#**<br />
``` F#
member UpdateMeasurementValue : 
        newMeasurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function UpdateMeasurementValue(newMeasurement);
```


#### Parameters
&nbsp;<dl><dt>newMeasurement</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br />New measurement value to update.</dd></dl>

## Remarks
Value is only stored if it is newer than the cached value.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ImmediateMeasurements">ImmediateMeasurements Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />