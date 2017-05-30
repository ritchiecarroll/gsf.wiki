# RouteMappingHighLatencyLowCpu.Initialize Method 
 

Assigns the status messaging callbacks.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Initialize(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> onStatusMessage,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> onProcessException
)
```

**VB**<br />
``` VB
Public Sub Initialize ( 
	onStatusMessage As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>),
	onProcessException As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)
)
```

**C++**<br />
``` C++
public:
virtual void Initialize(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ onStatusMessage, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ onProcessException
) sealed
```

**F#**<br />
``` F#
abstract Initialize : 
        onStatusMessage : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> * 
        onProcessException : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> -> unit 
override Initialize : 
        onStatusMessage : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> * 
        onProcessException : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Initialize(onStatusMessage, onProcessException);
```


#### Parameters
&nbsp;<dl><dt>onStatusMessage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />Raise status messages on this callback</dd><dt>onProcessException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Raise exceptions on this callback</dd></dl>

#### Implements
<a href="M_GSF_TimeSeries_Adapters_IRouteMappingTables_Initialize">IRouteMappingTables.Initialize(Action(String), Action(Exception))</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_RouteMappingHighLatencyLowCpu">RouteMappingHighLatencyLowCpu Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />