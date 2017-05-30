# AdapterLoader(*T*).OnAdapterUnloaded Method 
 

Raises the <a href="E_GSF_Adapters_AdapterLoader_1_AdapterUnloaded">AdapterUnloaded</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnAdapterUnloaded(
	T adapter
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnAdapterUnloaded ( 
	adapter As T
)
```

**C++**<br />
``` C++
protected:
virtual void OnAdapterUnloaded(
	T adapter
)
```

**F#**<br />
``` F#
abstract OnAdapterUnloaded : 
        adapter : 'T -> unit 
override OnAdapterUnloaded : 
        adapter : 'T -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnAdapterUnloaded(adapter);
```


#### Parameters
&nbsp;<dl><dt>adapter</dt><dd>Type: <a href="T_GSF_Adapters_AdapterLoader_1">*T*</a><br />Adapter instance to send to <a href="E_GSF_Adapters_AdapterLoader_1_AdapterUnloaded">AdapterUnloaded</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T) Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />