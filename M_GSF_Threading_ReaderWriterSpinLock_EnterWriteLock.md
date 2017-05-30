# ReaderWriterSpinLock.EnterWriteLock Method 
 

Enters the lock in write mode.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void EnterWriteLock()
```

**VB**<br />
``` VB
Public Sub EnterWriteLock
```

**C++**<br />
``` C++
public:
void EnterWriteLock()
```

**F#**<br />
``` F#
member EnterWriteLock : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function EnterWriteLock();
```


## Remarks
Upon successful acquisition of a write lock, use the `finally` block of a `try/finally` statement to call <a href="M_GSF_Threading_ReaderWriterSpinLock_ExitWriteLock">ExitWriteLock()</a>. One <a href="M_GSF_Threading_ReaderWriterSpinLock_ExitWriteLock">ExitWriteLock()</a> should be called for each EnterWriteLock().

## See Also


#### Reference
<a href="T_GSF_Threading_ReaderWriterSpinLock">ReaderWriterSpinLock Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />