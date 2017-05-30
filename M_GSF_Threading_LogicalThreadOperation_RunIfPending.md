# LogicalThreadOperation.RunIfPending Method 
 

Starts the operation over at the beginning if the operation is pending or sets the operation state back to not running so it can run again.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void RunIfPending()
```

**VB**<br />
``` VB
Public Sub RunIfPending
```

**C++**<br />
``` C++
public:
void RunIfPending()
```

**F#**<br />
``` F#
member RunIfPending : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function RunIfPending();
```


## Remarks
This method must be called at the end of an operation in order to set the state of the operation back to running or not running so that the operation can run again. The existence of this method makes this implementation different from other synchronized operations in that it requires more diligence on the user's part to signal when the operation is complete. In turn, this allows the user to implement complex operations that may involve asynchronous loops and signaling patterns that would not be possible with the <a href="T_GSF_Threading_ISynchronizedOperation">ISynchronizedOperation</a> interface.

## See Also


#### Reference
<a href="T_GSF_Threading_LogicalThreadOperation">LogicalThreadOperation Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />