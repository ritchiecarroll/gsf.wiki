# AsyncQueue(*T*).ProcessItemFunction Property 
 

Gets or sets item processing function.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T> ProcessItemFunction { get; set; }
```

**VB**<br />
``` VB
Public Property ProcessItemFunction As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of T)
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T>^ ProcessItemFunction {
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T>^ value);
}
```

**F#**<br />
``` F#
member ProcessItemFunction : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><'T> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ProcessItemFunction();
function set_ProcessItemFunction(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(<a href="T_GSF_Collections_AsyncQueue_1">*T*</a>)

## See Also


#### Reference
<a href="T_GSF_Collections_AsyncQueue_1">AsyncQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />