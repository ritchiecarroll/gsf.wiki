# Frame Constructor (Ticks, IDictionary(MeasurementKey, IMeasurement))
 

Constructs a new <a href="T_GSF_TimeSeries_Frame">Frame</a> given the specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Frame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> measurements
)
```

**VB**<br />
``` VB
Public Sub New ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	measurements As <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(Of <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)
)
```

**C++**<br />
``` C++
public:
Frame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ measurements
)
```

**F#**<br />
``` F#
new : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        measurements : <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> -> Frame
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Frame = function(timestamp, measurements);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />Timestamp, in ticks, for this <a href="T_GSF_TimeSeries_Frame">Frame</a>.</dd><dt>measurements</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">System.Collections.Generic.IDictionary</a>(<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)<br />Initial set of measurements to load into the <a href="T_GSF_TimeSeries_Frame">Frame</a>, if any.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Frame">Frame Class</a><br /><a href="Overload_GSF_TimeSeries_Frame__ctor">Frame Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />