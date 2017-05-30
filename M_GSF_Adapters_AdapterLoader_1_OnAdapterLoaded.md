# AdapterLoader(*T*).OnAdapterLoaded Method 
 

Raises the <a href="E_GSF_Adapters_AdapterLoader_1_AdapterLoaded">AdapterLoaded</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnAdapterLoaded(
	T adapter
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnAdapterLoaded ( 
	adapter As T
)
```

**C++**<br />
``` C++
protected:
virtual void OnAdapterLoaded(
	T adapter
)
```

**F#**<br />
``` F#
abstract OnAdapterLoaded : 
        adapter : 'T -> unit 
override OnAdapterLoaded : 
        adapter : 'T -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnAdapterLoaded(adapter);
```


#### Parameters
&nbsp;<dl><dt>adapter</dt><dd>Type: <a href="T_GSF_Adapters_AdapterLoader_1">*T*</a><br />Adapter instance to send to <a href="E_GSF_Adapters_AdapterLoader_1_AdapterLoaded">AdapterLoaded</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T) Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />