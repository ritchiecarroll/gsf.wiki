# AdapterLoader(*T*).MonitorAdapters Property 
 

Gets or sets a boolean value that indicates whether resource utilization of <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> executing in <a href="P_GSF_Adapters_AdapterLoader_1_IsolateAdapters">isolation</a> is to be monitored.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> MonitorAdapters { get; set; }
```

**VB**<br />
``` VB
Public Property MonitorAdapters As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> MonitorAdapters {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member MonitorAdapters : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_MonitorAdapters();
function set_MonitorAdapters(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks

Use <a href="P_GSF_Adapters_AdapterLoader_1_AllowableProcessMemoryUsage">AllowableProcessMemoryUsage</a>, <a href="P_GSF_Adapters_AdapterLoader_1_AllowableProcessProcessorUsage">AllowableProcessProcessorUsage</a>, <a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterMemoryUsage">AllowableAdapterMemoryUsage</a> and <a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterProcessorUsage">AllowableAdapterProcessorUsage</a> properties to configure how adapter resource utilization is to be monitored.

This option is ignored under Mono deployments.


## See Also


#### Reference
<a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T) Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />