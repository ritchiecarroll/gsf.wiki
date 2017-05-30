# SharedTimer.Enabled Property 
 

Gets or sets flag that indicates whether the <a href="T_GSF_Threading_SharedTimer">SharedTimer</a> should raise the <a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Enabled { get; set; }
```

**VB**<br />
``` VB
Public Property Enabled As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Enabled {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member Enabled : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Enabled();
function set_Enabled(value);
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the <a href="T_GSF_Threading_SharedTimer">SharedTimer</a> should raise the <a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a> event; otherwise, `false`. The default is `false`.

## See Also


#### Reference
<a href="T_GSF_Threading_SharedTimer">SharedTimer Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />