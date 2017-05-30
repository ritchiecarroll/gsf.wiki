# AdapterLoader(*T*).OnAdapterResourceUsageExceeded Method 
 

Raises the <a href="E_GSF_Adapters_AdapterLoader_1_AdapterResourceUsageExceeded">AdapterResourceUsageExceeded</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnAdapterResourceUsageExceeded(
	T adapter
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnAdapterResourceUsageExceeded ( 
	adapter As T
)
```

**C++**<br />
``` C++
protected:
virtual void OnAdapterResourceUsageExceeded(
	T adapter
)
```

**F#**<br />
``` F#
abstract OnAdapterResourceUsageExceeded : 
        adapter : 'T -> unit 
override OnAdapterResourceUsageExceeded : 
        adapter : 'T -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnAdapterResourceUsageExceeded(adapter);
```


#### Parameters
&nbsp;<dl><dt>adapter</dt><dd>Type: <a href="T_GSF_Adapters_AdapterLoader_1">*T*</a><br />Adapter instance to send to <a href="E_GSF_Adapters_AdapterLoader_1_AdapterResourceUsageExceeded">AdapterResourceUsageExceeded</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T) Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />