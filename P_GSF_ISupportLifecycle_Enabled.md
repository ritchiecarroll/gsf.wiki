# ISupportLifecycle.Enabled Property 
 

Gets or sets a boolean value that indicates whether the object is enabled.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Enabled { get; set; }
```

**VB**<br />
``` VB
Property Enabled As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Enabled {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
abstract Enabled : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Enabled();
function set_Enabled(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
Typical implementation of Enabled should suspend the internal processing when the object is disabled and resume processing when the object is enabled.

## See Also


#### Reference
<a href="T_GSF_ISupportLifecycle">ISupportLifecycle Interface</a><br /><a href="N_GSF">GSF Namespace</a><br />