# MeasurementKey.LookUpOrCreate Method (Guid, String)
 

Performs a lookup by signal ID and, failing that, attempts to create the key using the given signal ID and the parsed source, and ID.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> LookUpOrCreate(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> signalID,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> value
)
```

**VB**<br />
``` VB
Public Shared Function LookUpOrCreate ( 
	signalID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^ LookUpOrCreate(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> signalID, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value
)
```

**F#**<br />
``` F#
static member LookUpOrCreate : 
        signalID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.MeasurementKey.LookUpOrCreate = function(signalID, value);
```


#### Parameters
&nbsp;<dl><dt>signalID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The signal ID of the key to be looked up.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string representation of the <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a><br />If the lookup succeeds, an existing measurement key with a matching signalID. If creation succeeds, a new measurement key with matching signal ID, source, and ID. Otherwise, <a href="F_GSF_TimeSeries_MeasurementKey_Undefined">Undefined</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey Class</a><br /><a href="Overload_GSF_TimeSeries_MeasurementKey_LookUpOrCreate">LookUpOrCreate Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />