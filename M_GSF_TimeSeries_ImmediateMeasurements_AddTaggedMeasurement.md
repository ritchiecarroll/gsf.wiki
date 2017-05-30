# ImmediateMeasurements.AddTaggedMeasurement Method 
 

Associates a new measurement ID with a tag, creating the new tag if needed.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddTaggedMeasurement(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> tag,
	<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> id
)
```

**VB**<br />
``` VB
Public Sub AddTaggedMeasurement ( 
	tag As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	id As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>
)
```

**C++**<br />
``` C++
public:
void AddTaggedMeasurement(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ tag, 
	<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^ id
)
```

**F#**<br />
``` F#
member AddTaggedMeasurement : 
        tag : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        id : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function AddTaggedMeasurement(tag, id);
```


#### Parameters
&nbsp;<dl><dt>tag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> to represent the key.</dd><dt>id</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementKey">GSF.TimeSeries.MeasurementKey</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> ID to associate with the tag.</dd></dl>

## Remarks
Allows you to define "grouped" points so you can aggregate certain measurements.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ImmediateMeasurements">ImmediateMeasurements Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />