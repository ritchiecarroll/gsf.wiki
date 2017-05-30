# RoutingTables.CalculateRoutingTables Method 
 

Spawn routing tables recalculation.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void CalculateRoutingTables(
	<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] inputMeasurementKeysRestriction
)
```

**VB**<br />
``` VB
Public Overridable Sub CalculateRoutingTables ( 
	inputMeasurementKeysRestriction As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>()
)
```

**C++**<br />
``` C++
public:
virtual void CalculateRoutingTables(
	array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ inputMeasurementKeysRestriction
)
```

**F#**<br />
``` F#
abstract CalculateRoutingTables : 
        inputMeasurementKeysRestriction : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] -> unit 
override CalculateRoutingTables : 
        inputMeasurementKeysRestriction : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] -> unit 
```

**JavaScript**<br />
``` JavaScript
function CalculateRoutingTables(inputMeasurementKeysRestriction);
```


#### Parameters
&nbsp;<dl><dt>inputMeasurementKeysRestriction</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementKey">GSF.TimeSeries.MeasurementKey</a>[]<br />Input measurement keys restriction.</dd></dl>

## Remarks
Set the *inputMeasurementKeysRestriction* to null to use full adapter I/O routing demands.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_RoutingTables">RoutingTables Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />