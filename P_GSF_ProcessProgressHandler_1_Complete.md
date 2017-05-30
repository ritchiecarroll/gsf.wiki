# ProcessProgressHandler(*TUnit*).Complete Property 
 

Gets or sets current process progress (i.e., number of units completed processing so far) - note that when this property value is assigned, the callback function is automatically called with updated <a href="T_GSF_ProcessProgress_1">ProcessProgress(TUnit)</a> instance so consumer can track progress.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TUnit Complete { get; set; }
```

**VB**<br />
``` VB
Public Property Complete As TUnit
	Get
	Set
```

**C++**<br />
``` C++
public:
property TUnit Complete {
	TUnit get ();
	void set (TUnit value);
}
```

**F#**<br />
``` F#
member Complete : 'TUnit with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Complete();
function set_Complete(value);
```


#### Property Value
Type: <a href="T_GSF_ProcessProgressHandler_1">*TUnit*</a><br />Number of units completed processing so far.

## See Also


#### Reference
<a href="T_GSF_ProcessProgressHandler_1">ProcessProgressHandler(TUnit) Class</a><br /><a href="N_GSF">GSF Namespace</a><br />