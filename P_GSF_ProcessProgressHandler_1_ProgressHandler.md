# ProcessProgressHandler(*TUnit*).ProgressHandler Property 
 

Gets or sets reference to delegate handler used as a callback to report process progress.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><TUnit>> ProgressHandler { get; set; }
```

**VB**<br />
``` VB
Public Property ProgressHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(Of TUnit))
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><TUnit>^>^ ProgressHandler {
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><TUnit>^>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><TUnit>^>^ value);
}
```

**F#**<br />
``` F#
member ProgressHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><'TUnit>> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ProgressHandler();
function set_ProgressHandler(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(<a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(<a href="T_GSF_ProcessProgressHandler_1">*TUnit*</a>))

## See Also


#### Reference
<a href="T_GSF_ProcessProgressHandler_1">ProcessProgressHandler(TUnit) Class</a><br /><a href="N_GSF">GSF Namespace</a><br />