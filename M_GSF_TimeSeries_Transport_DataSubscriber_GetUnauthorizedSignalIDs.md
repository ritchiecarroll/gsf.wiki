# DataSubscriber.GetUnauthorizedSignalIDs Method 
 

Returns the measurements signal IDs that were unauthorized after the last successful subscription request.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Gets unauthorized signal IDs from last subscription request.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })]
public virtual <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>[] GetUnauthorizedSignalIDs()
```

**VB**<br />
``` VB
<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Gets unauthorized signal IDs from last subscription request.", 
	New <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>() { ... })>
Public Overridable Function GetUnauthorizedSignalIDs As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>()
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>(L"Gets unauthorized signal IDs from last subscription request.", 
	__gc new array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ { ... })]
virtual array<<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>>^ GetUnauthorizedSignalIDs()
```

**F#**<br />
``` F#
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Gets unauthorized signal IDs from last subscription request.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
abstract GetUnauthorizedSignalIDs : unit -> <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>[] 
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Gets unauthorized signal IDs from last subscription request.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
override GetUnauthorizedSignalIDs : unit -> <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>[] 
```

**JavaScript**<br />
``` JavaScript
function GetUnauthorizedSignalIDs();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>[]<br />\[Missing <returns> documentation for "M:GSF.TimeSeries.Transport.DataSubscriber.GetUnauthorizedSignalIDs"\]

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />