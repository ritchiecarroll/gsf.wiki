# SynchronizedOperationBase.ExecuteActionAsync Method 
 

Executes the action on a separate thread.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected abstract void ExecuteActionAsync()
```

**VB**<br />
``` VB
Protected MustOverride Sub ExecuteActionAsync
```

**C++**<br />
``` C++
protected:
virtual void ExecuteActionAsync() abstract
```

**F#**<br />
``` F#
abstract ExecuteActionAsync : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function ExecuteActionAsync();
```


## Remarks
Implementers should call <a href="M_GSF_Threading_SynchronizedOperationBase_ExecuteAction">ExecuteAction()</a> on a separate thread and check the return value. If it returns true, that means it needs to run again. The following is a sample implementation using a regular dedicated thread. 
```
protected override void ExecuteActionAsync()
{
    Thread actionThread = new Thread(() =>
    {
        while (ExecuteAction())
        {
        }
    });

    actionThread.Start();
}
```


## See Also


#### Reference
<a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />