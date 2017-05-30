# MeasurementKey.LookUpOrCreate Method (Guid, String, UInt32)
 

Performs a lookup by signal ID and, failing that, attempts to create the key using the given signal ID, source, and ID.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> LookUpOrCreate(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> signalID,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> id
)
```

**VB**<br />
``` VB
Public Shared Function LookUpOrCreate ( 
	signalID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	source As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	id As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
) As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^ LookUpOrCreate(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> signalID, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> id
)
```

**F#**<br />
``` F#
static member LookUpOrCreate : 
        signalID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        source : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        id : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.MeasurementKey.LookUpOrCreate = function(signalID, source, id);
```


#### Parameters
&nbsp;<dl><dt>signalID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The signal ID of the key to be looked up.</dd><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The source to use for the key if the lookup fails.</dd><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The ID to use for the key if the lookup fails.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a><br />If the lookup succeeds, an existing measurement key with a matching signalID. If creation succeeds, a new measurement key with matching signal ID, source, and ID. Otherwise, <a href="F_GSF_TimeSeries_MeasurementKey_Undefined">Undefined</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey Class</a><br /><a href="Overload_GSF_TimeSeries_MeasurementKey_LookUpOrCreate">LookUpOrCreate Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />