# ActionAdapterCollection.UnpublishedSamples Event
 

This event is raised every five seconds allowing consumer to track current number of unpublished seconds of data in the queue.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>> UnpublishedSamples
```

**VB**<br />
``` VB
Public Event UnpublishedSamples As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ UnpublishedSamples {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
}
```

**F#**<br />
``` F#
abstract UnpublishedSamples : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>
override UnpublishedSamples : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>
```

**JavaScript**<br />
``` JavaScript
function add_UnpublishedSamples(value);
function remove_UnpublishedSamples(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>))

#### Implements
<a href="E_GSF_TimeSeries_Adapters_IActionAdapter_UnpublishedSamples">IActionAdapter.UnpublishedSamples</a><br />

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is the total number of unpublished seconds of data.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />