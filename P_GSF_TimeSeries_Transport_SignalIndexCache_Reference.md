# SignalIndexCache.Reference Property 
 

Gets or sets integer signal index cross reference dictionary.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a>, <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>> Reference { get; set; }
```

**VB**<br />
``` VB
Public Property Reference As <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>, <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>)
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a>, <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ Reference {
	<a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a>, <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a>, <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ value);
}
```

**F#**<br />
``` F#
member Reference : <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a>, <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Reference();
function set_Reference(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>, <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>)

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />