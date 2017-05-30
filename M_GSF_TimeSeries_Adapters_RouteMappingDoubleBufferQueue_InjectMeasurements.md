# RouteMappingDoubleBufferQueue.InjectMeasurements Method 
 

This method will directly inject measurements into the routing table and use a shared local input adapter. For contention reasons, it is not recommended this be its default use case, but it is necessary at times.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void InjectMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sender,
	<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>>> measurements
)
```

**VB**<br />
``` VB
Public Sub InjectMeasurements ( 
	sender As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	measurements As <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(Of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>))
)
```

**C++**<br />
``` C++
public:
virtual void InjectMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sender, 
	<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^>^ measurements
) sealed
```

**F#**<br />
``` F#
abstract InjectMeasurements : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        measurements : <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>>> -> unit 
override InjectMeasurements : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        measurements : <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function InjectMeasurements(sender, measurements);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />the sender object</dd><dt>measurements</dt><dd>Type: <a href="T_GSF_EventArgs_1">GSF.EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>))<br />the event arguments</dd></dl>

#### Implements
<a href="M_GSF_TimeSeries_Adapters_IRouteMappingTables_InjectMeasurements">IRouteMappingTables.InjectMeasurements(Object, EventArgs(ICollection(IMeasurement)))</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_RouteMappingDoubleBufferQueue">RouteMappingDoubleBufferQueue Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />