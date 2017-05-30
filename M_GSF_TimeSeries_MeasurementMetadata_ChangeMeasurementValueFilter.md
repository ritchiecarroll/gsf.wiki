# MeasurementMetadata.ChangeMeasurementValueFilter Method 
 

Creates a new instance of <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a> using the provided *measurementValueFilter*. All other fields remain the same.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a> ChangeMeasurementValueFilter(
	<a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a> measurementValueFilter
)
```

**VB**<br />
``` VB
Public Function ChangeMeasurementValueFilter ( 
	measurementValueFilter As <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a>
) As <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a>^ ChangeMeasurementValueFilter(
	<a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a>^ measurementValueFilter
)
```

**F#**<br />
``` F#
member ChangeMeasurementValueFilter : 
        measurementValueFilter : <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a> -> <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a> 

```

**JavaScript**<br />
``` JavaScript
function ChangeMeasurementValueFilter(measurementValueFilter);
```


#### Parameters
&nbsp;<dl><dt>measurementValueFilter</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">GSF.TimeSeries.MeasurementValueFilterFunction</a><br />the measurementValueFilter to set.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a><br />New instance of <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a> using the provided *measurementValueFilter*.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />