# MeasurementKey.RuntimeID Property 
 

A unique ID that is assigned at runtime to identify this instance of <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>. This value will change between life cycles, so it cannot be used to compare <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> instances that are running out of process or in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RuntimeID { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property RuntimeID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RuntimeID {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
}
```

**F#**<br />
``` F#
member RuntimeID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_RuntimeID();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
Since each <a href="P_GSF_TimeSeries_MeasurementKey_SignalID">SignalID</a> is only tied to a single <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> object, this provides another unique identifier that is zero indexed. This allows certain optimizations such as array lookups.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />