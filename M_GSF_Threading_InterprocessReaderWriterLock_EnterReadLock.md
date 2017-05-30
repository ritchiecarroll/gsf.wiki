# InterprocessReaderWriterLock.EnterReadLock Method 
 

Tries to enter the lock in read mode.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void EnterReadLock()
```

**VB**<br />
``` VB
Public Sub EnterReadLock
```

**C++**<br />
``` C++
public:
void EnterReadLock()
```

**F#**<br />
``` F#
member EnterReadLock : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function EnterReadLock();
```


## Remarks
Upon successful acquisition of a read lock, use the `finally` block of a `try/finally` statement to call <a href="M_GSF_Threading_InterprocessReaderWriterLock_ExitReadLock">ExitReadLock()</a>. One <a href="M_GSF_Threading_InterprocessReaderWriterLock_ExitReadLock">ExitReadLock()</a> should be called for each EnterReadLock() or <a href="M_GSF_Threading_InterprocessReaderWriterLock_TryEnterReadLock">TryEnterReadLock(Int32)</a>.

## See Also


#### Reference
<a href="T_GSF_Threading_InterprocessReaderWriterLock">InterprocessReaderWriterLock Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />