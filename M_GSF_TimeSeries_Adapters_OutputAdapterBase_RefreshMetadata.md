# OutputAdapterBase.RefreshMetadata Method 
 

Initiates request for metadata refresh for <a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase</a>, if implemented.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Requests metadata refresh of output adapter.", new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })]
public void RefreshMetadata()
```

**VB**<br />
``` VB
<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Requests metadata refresh of output adapter.", New <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>() { ... })>
Public Sub RefreshMetadata
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>(L"Requests metadata refresh of output adapter.", 
	__gc new array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ { ... })]
void RefreshMetadata()
```

**F#**<br />
``` F#
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Requests metadata refresh of output adapter.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
member RefreshMetadata : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function RefreshMetadata();
```


## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />