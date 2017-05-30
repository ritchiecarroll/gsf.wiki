# ManagedThread.Join Method 
 

Blocks the calling thread until a thread terminates or the specified time elapses, while continuing to perform standard COM and SendMessage pumping.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Join()
```

**VB**<br />
``` VB
Public Sub Join
```

**C++**<br />
``` C++
public:
void Join()
```

**F#**<br />
``` F#
member Join : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function Join();
```


## Remarks
This is only available for standard threads - queued threads don't have an associated thread until they are executing.

## See Also


#### Reference
<a href="T_GSF_Threading_ManagedThread">ManagedThread Class</a><br /><a href="Overload_GSF_Threading_ManagedThread_Join">Join Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />