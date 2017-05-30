# SharedTimer.AutoReset Property 
 

Gets or sets flag that indicates whether the <a href="T_GSF_Threading_SharedTimer">SharedTimer</a> should raise the <a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a> event only once `false` or repeatedly `true`.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AutoReset { get; set; }
```

**VB**<br />
``` VB
Public Property AutoReset As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AutoReset {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member AutoReset : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_AutoReset();
function set_AutoReset(value);
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` the <a href="T_GSF_Threading_SharedTimer">SharedTimer</a> should raise the <a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a> event each time the interval elapses; otherwise, `false` if it should raise the <a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a> event only once, after the first time the interval elapses. The default is `true`.

## See Also


#### Reference
<a href="T_GSF_Threading_SharedTimer">SharedTimer Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />