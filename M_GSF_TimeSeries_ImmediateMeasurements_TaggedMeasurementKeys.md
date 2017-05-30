# ImmediateMeasurements.TaggedMeasurementKeys Method 
 

Returns measurement list of specified tag, if it exists.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>> TaggedMeasurementKeys(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> tag
)
```

**VB**<br />
``` VB
Public Function TaggedMeasurementKeys ( 
	tag As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection</a>(Of <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>)
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ TaggedMeasurementKeys(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ tag
)
```

**F#**<br />
``` F#
member TaggedMeasurementKeys : 
        tag : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>> 

```

**JavaScript**<br />
``` JavaScript
function TaggedMeasurementKeys(tag);
```


#### Parameters
&nbsp;<dl><dt>tag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that indicates the tag to use.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection</a>(<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>)<br />A collection of measurement keys.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ImmediateMeasurements">ImmediateMeasurements Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />