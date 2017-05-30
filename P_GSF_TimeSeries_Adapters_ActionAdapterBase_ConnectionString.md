# ActionAdapterBase.ConnectionString Property 
 

Gets or sets key/value pair connection information specific to action adapter.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ConnectionString { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property ConnectionString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ConnectionString {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
abstract ConnectionString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
override ConnectionString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_ConnectionString();
function set_ConnectionString(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IAdapter_ConnectionString">IAdapter.ConnectionString</a><br />

## Remarks

Example connection string using manually defined measurements:<br />`framesPerSecond=30; lagTime=1.0; leadTime=0.5; minimumMeasurementsToUse=-1; useLocalClockAsRealTime=true; allowSortsByArrival=false;`<br />`inputMeasurementKeys={P1:1245;P1:1247;P2:1335};`<br />`outputMeasurements={P3:1345,60.0,1.0;P3:1346;P3:1347}`<br /> When defined manually, elements in key:<br /> * inputMeasurementKeys are defined as "ArchiveSource:PointID"<br /> * outputMeasurements are defined as "ArchiveSource:PointID,Adder,Multiplier", the adder and multiplier are optional defaulting to 0.0 and 1.0 respectively. <br />

Example connection string using measurements defined in a <a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_DataSource">DataSource</a> table:<br />`framesPerSecond=30; lagTime=1.0; leadTime=0.5; minimumMeasurementsToUse=-1; useLocalClockAsRealTime=true; allowSortsByArrival=false;`<br />`inputMeasurementKeys={FILTER ActiveMeasurements WHERE Company='GSF' AND SignalType='FREQ' ORDER BY ID};`<br />`outputMeasurements={FILTER ActiveMeasurements WHERE SignalType IN ('IPHA','VPHA') AND Phase='+'}`<br /><br /> Basic filtering syntax is as follows:<br /><br /> {FILTER <TableName> WHERE <Expression> [ORDER BY <SortField>]}<br /><br /> Source tables are expected to have at least the following fields:<br />
&nbsp;<table><tr><th>Name</th><th>Type</th><th>Description.</th></tr><tr><td>ID</td><td>NVARCHAR</td><td>Measurement key formatted as: ArchiveSource:PointID.</td></tr><tr><td>PointTag</td><td>NVARCHAR</td><td>Point tag of measurement.</td></tr><tr><td>Adder</td><td>FLOAT</td><td>Adder to apply to value, if any (default to 0.0).</td></tr><tr><td>Multiplier</td><td>FLOAT</td><td>Multiplier to apply to value, if any (default to 1.0).</td></tr></table>&nbsp;
Note that framesPerSecond, lagTime and leadTime are required parameters, all other parameters are optional.


## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />