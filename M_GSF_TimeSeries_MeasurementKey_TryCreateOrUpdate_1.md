# MeasurementKey.TryCreateOrUpdate Method (Guid, String, UInt32, MeasurementKey)
 

Constructs a new <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> given the specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryCreateOrUpdate(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> signalID,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> id,
	out <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> key
)
```

**VB**<br />
``` VB
Public Shared Function TryCreateOrUpdate ( 
	signalID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	source As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	id As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef key As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryCreateOrUpdate(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> signalID, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> id, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^% key
)
```

**F#**<br />
``` F#
static member TryCreateOrUpdate : 
        signalID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        source : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        id : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> * 
        key : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.MeasurementKey.TryCreateOrUpdate = function(signalID, source, id, key);
```


#### Parameters
&nbsp;<dl><dt>signalID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br /><a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> ID of associated signal, if defined.</dd><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Source of the measurement that this <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> represents (e.g., name of archive).</dd><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />Numeric ID of the measurement that this <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> represents.</dd><dt>key</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementKey">GSF.TimeSeries.MeasurementKey</a><br />The measurement key that was created or updated or <a href="F_GSF_TimeSeries_MeasurementKey_Undefined">Undefined</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the measurement key was successfully created or updated, false otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*signalID* cannot be empty.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*source* cannot be null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey Class</a><br /><a href="Overload_GSF_TimeSeries_MeasurementKey_TryCreateOrUpdate">TryCreateOrUpdate Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />