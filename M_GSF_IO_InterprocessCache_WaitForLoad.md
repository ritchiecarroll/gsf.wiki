# InterprocessCache.WaitForLoad Method 
 

Blocks current thread and waits for any pending load to complete; wait time is `<a href="P_GSF_IO_InterprocessCache_RetryDelayInterval">RetryDelayInterval</a> * <a href="P_GSF_IO_InterprocessCache_MaximumRetryAttempts">MaximumRetryAttempts</a>`.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void WaitForLoad()
```

**VB**<br />
``` VB
Public Overridable Sub WaitForLoad
```

**C++**<br />
``` C++
public:
virtual void WaitForLoad()
```

**F#**<br />
``` F#
abstract WaitForLoad : unit -> unit 
override WaitForLoad : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function WaitForLoad();
```


## See Also


#### Reference
<a href="T_GSF_IO_InterprocessCache">InterprocessCache Class</a><br /><a href="Overload_GSF_IO_InterprocessCache_WaitForLoad">WaitForLoad Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />