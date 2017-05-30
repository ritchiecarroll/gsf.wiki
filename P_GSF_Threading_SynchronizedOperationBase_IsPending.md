# SynchronizedOperationBase.IsPending Property 
 

Gets a value to indiate whether the synchronized operation has an additional operation that is pending execution after the currently running action has completed.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsPending { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property IsPending As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsPending {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () sealed;
}
```

**F#**<br />
``` F#
abstract IsPending : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
override IsPending : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_IsPending();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_Threading_ISynchronizedOperation_IsPending">ISynchronizedOperation.IsPending</a><br />

## See Also


#### Reference
<a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />