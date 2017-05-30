# Frame.Measurements Property 
 

Keyed measurements in this <a href="T_GSF_TimeSeries_Frame">Frame</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> Measurements { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property Measurements As <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a>(Of <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ Measurements {
	<a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ get () sealed;
}
```

**F#**<br />
``` F#
abstract Measurements : <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> with get
override Measurements : <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> with get
```

**JavaScript**<br />
``` JavaScript
function get_Measurements();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a>(<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)

#### Implements
<a href="P_GSF_TimeSeries_IFrame_Measurements">IFrame.Measurements</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Frame">Frame Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />