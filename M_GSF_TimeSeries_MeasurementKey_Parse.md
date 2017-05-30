# MeasurementKey.Parse Method 
 

Converts the string representation of a <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> into its value equivalent.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> value
)
```

**VB**<br />
``` VB
Public Shared Function Parse ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^ Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value
)
```

**F#**<br />
``` F#
static member Parse : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.MeasurementKey.Parse = function(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string representing the <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> to convert.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a><br />A <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> value equivalent the representation contained in *value*.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>The value is not in the correct format for a <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> value.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />