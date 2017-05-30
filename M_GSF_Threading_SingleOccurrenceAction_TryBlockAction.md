# SingleOccurrenceAction.TryBlockAction Method (Action)
 

Attempts to block this class from being signaled.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryBlockAction(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> executeIfSuccessful
)
```

**VB**<br />
``` VB
Public Function TryBlockAction ( 
	executeIfSuccessful As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryBlockAction(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ executeIfSuccessful
)
```

**F#**<br />
``` F#
member TryBlockAction : 
        executeIfSuccessful : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryBlockAction(executeIfSuccessful);
```


#### Parameters
&nbsp;<dl><dt>executeIfSuccessful</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />A callback to execute if the block was successful</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the method was executed, false otherwise.

## See Also


#### Reference
<a href="T_GSF_Threading_SingleOccurrenceAction">SingleOccurrenceAction Class</a><br /><a href="Overload_GSF_Threading_SingleOccurrenceAction_TryBlockAction">TryBlockAction Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />