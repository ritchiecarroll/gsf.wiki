# Measurement.MeasurementValueFilter Property 
 

Gets function used to apply a down-sampling filter over a sequence of <a href="T_GSF_TimeSeries_Measurement">Measurement</a> values.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a> MeasurementValueFilter { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property MeasurementValueFilter As <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a>^ MeasurementValueFilter {
	<a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a>^ get () sealed;
}
```

**F#**<br />
``` F#
abstract MeasurementValueFilter : <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a> with get
override MeasurementValueFilter : <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_MeasurementValueFilter();

```


#### Property Value
Type: <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a>

#### Implements
<a href="P_GSF_TimeSeries_IMeasurement_MeasurementValueFilter">IMeasurement.MeasurementValueFilter</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Measurement">Measurement Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />