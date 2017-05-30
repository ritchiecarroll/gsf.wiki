# ActionAdapterCollection.DiscardingMeasurements Event
 

This event is raised if there are any measurements being discarded during the sorting process.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>>>> DiscardingMeasurements
```

**VB**<br />
``` VB
Public Event DiscardingMeasurements As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^>^>^ DiscardingMeasurements {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^>^>^ value);
}
```

**F#**<br />
``` F#
abstract DiscardingMeasurements : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>>>>
override DiscardingMeasurements : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>>>>
```

**JavaScript**<br />
``` JavaScript
function add_DiscardingMeasurements(value);
function remove_DiscardingMeasurements(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)))

#### Implements
<a href="E_GSF_TimeSeries_Adapters_IActionAdapter_DiscardingMeasurements">IActionAdapter.DiscardingMeasurements</a><br />

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is the enumeration of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values that are being discarded during the sorting process.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />