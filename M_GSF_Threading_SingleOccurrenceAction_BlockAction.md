# SingleOccurrenceAction.BlockAction Method (Action, Action)
 

Attempts to block this class from being signaled.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void BlockAction(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> executeIfSuccessful,
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> executeIfFailed
)
```

**VB**<br />
``` VB
Public Sub BlockAction ( 
	executeIfSuccessful As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>,
	executeIfFailed As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>
)
```

**C++**<br />
``` C++
public:
void BlockAction(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ executeIfSuccessful, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ executeIfFailed
)
```

**F#**<br />
``` F#
member BlockAction : 
        executeIfSuccessful : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> * 
        executeIfFailed : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function BlockAction(executeIfSuccessful, executeIfFailed);
```


#### Parameters
&nbsp;<dl><dt>executeIfSuccessful</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />A callback to execute if the block was successful</dd><dt>executeIfFailed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />A callback to execute if the block was unsuccessful</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_SingleOccurrenceAction">SingleOccurrenceAction Class</a><br /><a href="Overload_GSF_Threading_SingleOccurrenceAction_BlockAction">BlockAction Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />