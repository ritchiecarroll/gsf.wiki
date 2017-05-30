# MeasurementKey.EstablishDefaultCache Method 
 

Establish default <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> cache.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void EstablishDefaultCache(
	<a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a> connection,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> adapterType,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> measurementTable = "ActiveMeasurement"
)
```

**VB**<br />
``` VB
Public Shared Sub EstablishDefaultCache ( 
	connection As <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>,
	adapterType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	Optional measurementTable As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "ActiveMeasurement"
)
```

**C++**<br />
``` C++
public:
static void EstablishDefaultCache(
	<a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>^ connection, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ adapterType, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ measurementTable = L"ActiveMeasurement"
)
```

**F#**<br />
``` F#
static member EstablishDefaultCache : 
        connection : <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a> * 
        adapterType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        ?measurementTable : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _measurementTable = defaultArg measurementTable "ActiveMeasurement"
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.MeasurementKey.EstablishDefaultCache = function(connection, adapterType, measurementTable);
```


#### Parameters
&nbsp;<dl><dt>connection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">System.Data.IDbConnection</a><br />The database connection.</dd><dt>adapterType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The database adapter type.</dd><dt>measurementTable (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Measurement table name used to load measurement key cache.</dd></dl>

## Remarks
Source tables are expected to have at least the following fields: 
```
ID          NVARCHAR    Measurement key formatted as: ArchiveSource:PointID
SignalID    GUID        Unique identification for measurement
```


## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />