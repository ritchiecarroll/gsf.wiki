# InterprocessReaderWriterLock.ExitReadLock Method 
 

Exits read mode and returns the prior read lock count.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ExitReadLock()
```

**VB**<br />
``` VB
Public Function ExitReadLock As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ExitReadLock()
```

**F#**<br />
``` F#
member ExitReadLock : unit -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
function ExitReadLock();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.Threading.InterprocessReaderWriterLock.ExitReadLock"\]

## Remarks
Upon successful acquisition of a read lock, use the `finally` block of a `try/finally` statement to call ExitReadLock(). One ExitReadLock() should be called for each <a href="M_GSF_Threading_InterprocessReaderWriterLock_EnterReadLock">EnterReadLock()</a> or <a href="M_GSF_Threading_InterprocessReaderWriterLock_TryEnterReadLock">TryEnterReadLock(Int32)</a>.

## See Also


#### Reference
<a href="T_GSF_Threading_InterprocessReaderWriterLock">InterprocessReaderWriterLock Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />