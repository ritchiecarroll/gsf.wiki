# InterprocessCache.WaitForSave Method 
 

Blocks current thread and waits for any pending save to complete; wait time is `<a href="P_GSF_IO_InterprocessCache_RetryDelayInterval">RetryDelayInterval</a> * <a href="P_GSF_IO_InterprocessCache_MaximumRetryAttempts">MaximumRetryAttempts</a>`.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void WaitForSave()
```

**VB**<br />
``` VB
Public Overridable Sub WaitForSave
```

**C++**<br />
``` C++
public:
virtual void WaitForSave()
```

**F#**<br />
``` F#
abstract WaitForSave : unit -> unit 
override WaitForSave : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function WaitForSave();
```


## See Also


#### Reference
<a href="T_GSF_IO_InterprocessCache">InterprocessCache Class</a><br /><a href="Overload_GSF_IO_InterprocessCache_WaitForSave">WaitForSave Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />