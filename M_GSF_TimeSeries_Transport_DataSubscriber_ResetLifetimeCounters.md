# DataSubscriber.ResetLifetimeCounters Method 
 

Resets the counters for the lifetime statistics without interrupting the adapter's operations.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Resets the counters for the lifetime statistics without interrupting the adapter's operations.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })]
public virtual void ResetLifetimeCounters()
```

**VB**<br />
``` VB
<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Resets the counters for the lifetime statistics without interrupting the adapter's operations.", 
	New <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>() { ... })>
Public Overridable Sub ResetLifetimeCounters
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>(L"Resets the counters for the lifetime statistics without interrupting the adapter's operations.", 
	__gc new array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ { ... })]
virtual void ResetLifetimeCounters()
```

**F#**<br />
``` F#
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Resets the counters for the lifetime statistics without interrupting the adapter's operations.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
abstract ResetLifetimeCounters : unit -> unit 
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Resets the counters for the lifetime statistics without interrupting the adapter's operations.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
override ResetLifetimeCounters : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function ResetLifetimeCounters();
```


## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />