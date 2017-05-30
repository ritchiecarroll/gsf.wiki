# InterprocessReaderWriterLock.ExitWriteLock Method 
 

Exits write mode.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ExitWriteLock()
```

**VB**<br />
``` VB
Public Sub ExitWriteLock
```

**C++**<br />
``` C++
public:
void ExitWriteLock()
```

**F#**<br />
``` F#
member ExitWriteLock : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function ExitWriteLock();
```


## Remarks
Upon successful acquisition of a write lock, use the `finally` block of a `try/finally` statement to call ExitWriteLock(). One ExitWriteLock() should be called for each <a href="M_GSF_Threading_InterprocessReaderWriterLock_EnterWriteLock">EnterWriteLock()</a> or <a href="M_GSF_Threading_InterprocessReaderWriterLock_TryEnterWriteLock">TryEnterWriteLock(Int32)</a>.

## See Also


#### Reference
<a href="T_GSF_Threading_InterprocessReaderWriterLock">InterprocessReaderWriterLock Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />