# SynchronizedOperationBase.ExecuteAction Method 
 

Executes the action once on the current thread.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ExecuteAction()
```

**VB**<br />
``` VB
Protected Function ExecuteAction As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ExecuteAction()
```

**F#**<br />
``` F#
member ExecuteAction : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function ExecuteAction();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the action was pending and needs to run again; false otherwise.

## See Also


#### Reference
<a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />