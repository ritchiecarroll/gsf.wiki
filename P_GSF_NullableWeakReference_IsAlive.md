# NullableWeakReference.IsAlive Property 
 

Gets an indication whether the object referenced by the current NullableWeakReference object has been cleared or garbage collected.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsAlive { get; }
```

**VB**<br />
``` VB
Public Overrides ReadOnly Property IsAlive As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsAlive {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () override;
}
```

**F#**<br />
``` F#
abstract IsAlive : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
override IsAlive : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_IsAlive();

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the object referenced by the current NullableWeakReference object has not been garbage collected or cleared and is still accessible; otherwise, false.

## See Also


#### Reference
<a href="T_GSF_NullableWeakReference">NullableWeakReference Class</a><br /><a href="N_GSF">GSF Namespace</a><br />