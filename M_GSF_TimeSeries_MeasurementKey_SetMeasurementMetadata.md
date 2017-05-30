# MeasurementKey.SetMeasurementMetadata Method 
 

Updates the values of the <a href="P_GSF_TimeSeries_MeasurementKey_Metadata">Metadata</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SetMeasurementMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> tagName,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> adder,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> multiplier,
	<a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a> valueFilter
)
```

**VB**<br />
``` VB
Public Sub SetMeasurementMetadata ( 
	tagName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	adder As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	multiplier As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	valueFilter As <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a>
)
```

**C++**<br />
``` C++
public:
void SetMeasurementMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ tagName, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> adder, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> multiplier, 
	<a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a>^ valueFilter
)
```

**F#**<br />
``` F#
member SetMeasurementMetadata : 
        tagName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        adder : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        multiplier : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        valueFilter : <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function SetMeasurementMetadata(tagName, adder, multiplier, valueFilter);
```


#### Parameters
&nbsp;<dl><dt>tagName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Gets or sets the text based tag name.</dd><dt>adder</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Defines an offset to add to the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</dd><dt>multiplier</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Defines a multiplicative offset to apply to the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</dd><dt>valueFilter</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">GSF.TimeSeries.MeasurementValueFilterFunction</a><br />Defines the <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a> to use when downsampling this type of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />