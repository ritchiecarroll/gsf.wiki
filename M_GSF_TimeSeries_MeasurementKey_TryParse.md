# MeasurementKey.TryParse Method 
 

Attempts to convert the string representation of a <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> into its value equivalent.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryParse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> value,
	out <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> key
)
```

**VB**<br />
``` VB
Public Shared Function TryParse ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef key As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryParse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^% key
)
```

**F#**<br />
``` F#
static member TryParse : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        key : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.MeasurementKey.TryParse = function(value, key);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string representing the <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> to convert.</dd><dt>key</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementKey">GSF.TimeSeries.MeasurementKey</a><br />Output <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> in which to stored parsed value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />A `true` if <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>representation contained in *value* could be parsed; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />