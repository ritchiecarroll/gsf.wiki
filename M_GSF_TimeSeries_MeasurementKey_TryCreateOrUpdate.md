# MeasurementKey.TryCreateOrUpdate Method (Guid, String, MeasurementKey)
 

Constructs a new <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> given the specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryCreateOrUpdate(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> signalID,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> value,
	out <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> key
)
```

**VB**<br />
``` VB
Public Shared Function TryCreateOrUpdate ( 
	signalID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef key As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryCreateOrUpdate(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> signalID, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^% key
)
```

**F#**<br />
``` F#
static member TryCreateOrUpdate : 
        signalID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        key : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.MeasurementKey.TryCreateOrUpdate = function(signalID, value, key);
```


#### Parameters
&nbsp;<dl><dt>signalID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br /><a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> ID of associated signal, if defined.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string representation of the <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>.</dd><dt>key</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementKey">GSF.TimeSeries.MeasurementKey</a><br />The measurement key that was created or updated or <a href="F_GSF_TimeSeries_MeasurementKey_Undefined">Undefined</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the measurement key was successfully created or updated, false otherwise.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*signalID* cannot be empty.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Measurement key Source cannot be null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey Class</a><br /><a href="Overload_GSF_TimeSeries_MeasurementKey_TryCreateOrUpdate">TryCreateOrUpdate Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />