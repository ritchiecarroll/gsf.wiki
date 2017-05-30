# ImmediateMeasurements.Measurement Method (MeasurementKey)
 

Retrieves the specified immediate temporal measurement, creating it if needed.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a> Measurement(
	<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> id
)
```

**VB**<br />
``` VB
Public Function Measurement ( 
	id As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>
) As <a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a>^ Measurement(
	<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^ id
)
```

**F#**<br />
``` F#
member Measurement : 
        id : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> -> <a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a> 

```

**JavaScript**<br />
``` JavaScript
function Measurement(id);
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementKey">GSF.TimeSeries.MeasurementKey</a><br /><a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> based signal ID of measurement.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a><br />A <a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a> object.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ImmediateMeasurements">ImmediateMeasurements Class</a><br /><a href="Overload_GSF_TimeSeries_ImmediateMeasurements_Measurement">Measurement Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />