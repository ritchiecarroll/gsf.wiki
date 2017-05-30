# OutputAdapterBase.InternalProcessQueue Property 
 

Allows derived class access to internal processing queue.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> InternalProcessQueue { get; }
```

**VB**<br />
``` VB
Protected ReadOnly Property InternalProcessQueue As <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(Of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)
	Get
```

**C++**<br />
``` C++
protected:
property <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ InternalProcessQueue {
	<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ get ();
}
```

**F#**<br />
``` F#
member InternalProcessQueue : <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>> with get

```

**JavaScript**<br />
``` JavaScript
function get_InternalProcessQueue();

```


#### Property Value
Type: <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>)

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />