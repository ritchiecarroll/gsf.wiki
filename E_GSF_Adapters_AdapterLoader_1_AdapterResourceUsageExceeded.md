# AdapterLoader(*T*).AdapterResourceUsageExceeded Event
 

Occurs when an adapter has exceeded either the <a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterMemoryUsage">AllowableAdapterMemoryUsage</a> or <a href="P_GSF_Adapters_AdapterLoader_1_AllowableAdapterProcessorUsage">AllowableAdapterProcessorUsage</a>.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><T>> AdapterResourceUsageExceeded
```

**VB**<br />
``` VB
Public Event AdapterResourceUsageExceeded As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of T))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><T>^>^ AdapterResourceUsageExceeded {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><T>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><T>^>^ value);
}
```

**F#**<br />
``` F#
member AdapterResourceUsageExceeded : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><'T>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><'T>>

```

**JavaScript**<br />
``` JavaScript
function add_AdapterResourceUsageExceeded(value);
function remove_AdapterResourceUsageExceeded(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_Adapters_AdapterLoader_1">*T*</a>))

## See Also


#### Reference
<a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T) Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />