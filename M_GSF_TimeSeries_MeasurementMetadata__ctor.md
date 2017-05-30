# MeasurementMetadata Constructor 
 

Creates a <a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a>

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public MeasurementMetadata(
	<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> key,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> tagName,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> adder,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> multiplier,
	<a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a> measurementValueFilter
)
```

**VB**<br />
``` VB
Public Sub New ( 
	key As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>,
	tagName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	adder As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	multiplier As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	measurementValueFilter As <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a>
)
```

**C++**<br />
``` C++
public:
MeasurementMetadata(
	<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^ key, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ tagName, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> adder, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> multiplier, 
	<a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a>^ measurementValueFilter
)
```

**F#**<br />
``` F#
new : 
        key : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> * 
        tagName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        adder : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        multiplier : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        measurementValueFilter : <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a> -> MeasurementMetadata
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.MeasurementMetadata = function(key, tagName, adder, multiplier, measurementValueFilter);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementKey">GSF.TimeSeries.MeasurementKey</a><br />Gets or sets the primary key of this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.</dd><dt>tagName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Gets or sets the text based tag name of this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.</dd><dt>adder</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Defines an offset to add to the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</dd><dt>multiplier</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Defines a multiplicative offset to apply to the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</dd><dt>measurementValueFilter</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">GSF.TimeSeries.MeasurementValueFilterFunction</a><br />Gets or sets function used to apply a down-sampling filter over a sequence of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />