# PrecisionTimer.AutoReset Property 
 

Gets or sets a value indicating whether the <a href="T_GSF_PrecisionTimer">PrecisionTimer</a> should raise the <a href="E_GSF_PrecisionTimer_Tick">Tick</a> event each time the specified period elapses or only after the first time it elapses.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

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
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`true if the <a href="T_GSF_PrecisionTimer">PrecisionTimer</a> should raise the <a href="T_GSF_Ticks">Ticks</a> event each time the interval elapses; `false` if it should raise the event only once after the first time the interval elapses. The default is `true`.

## Remarks


## See Also


#### Reference
<a href="T_GSF_PrecisionTimer">PrecisionTimer Class</a><br /><a href="N_GSF">GSF Namespace</a><br />