# MeasurementKey.Metadata Property 
 

Gets the <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a> as they appear in the primary <a href="P_GSF_TimeSeries_Adapters_IAdapter_DataSource">DataSource</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a> Metadata { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Metadata As <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a>^ Metadata {
	<a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a>^ get ();
}
```

**F#**<br />
``` F#
member Metadata : <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_Metadata();

```


#### Property Value
Type: <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a>

## Remarks
This is to be considered the reference value. Adapters are free to change this inside specific <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> instances This value should only be updated upon change in the primary data source using <a href="M_GSF_TimeSeries_MeasurementKey_SetMeasurementMetadata">SetMeasurementMetadata(String, Double, Double, MeasurementValueFilterFunction)</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />