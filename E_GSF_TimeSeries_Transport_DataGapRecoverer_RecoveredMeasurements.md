# DataGapRecoverer.RecoveredMeasurements Event
 

Provides recovered measurements from temporal subscription.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>>>> RecoveredMeasurements
```

**VB**<br />
``` VB
Public Event RecoveredMeasurements As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(Of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^>^>^ RecoveredMeasurements {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^>^>^ value);
}
```

**F#**<br />
``` F#
member RecoveredMeasurements : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>>>>

```

**JavaScript**<br />
``` JavaScript
function add_RecoveredMeasurements(value);
function remove_RecoveredMeasurements(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)))

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is a collection of measurements for consumer to process.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataGapRecoverer">DataGapRecoverer Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />