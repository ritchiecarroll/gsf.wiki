# InterprocessReaderWriterLock.TryEnterWriteLock Method 
 

Tries to enter the lock in write mode, with an optional time-out.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryEnterWriteLock(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> millisecondsTimeout
)
```

**VB**<br />
``` VB
Public Function TryEnterWriteLock ( 
	millisecondsTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryEnterWriteLock(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> millisecondsTimeout
)
```

**F#**<br />
``` F#
member TryEnterWriteLock : 
        millisecondsTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryEnterWriteLock(millisecondsTimeout);
```


#### Parameters
&nbsp;<dl><dt>millisecondsTimeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of milliseconds to wait, or -1 (<a href="http://msdn2.microsoft.com/en-us/library/65fh19xy" target="_blank">Infinite</a>) to wait indefinitely.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the calling thread entered write mode, otherwise, `false`.

## Remarks

Upon successful acquisition of a write lock, use the `finally` block of a `try/finally` statement to call <a href="M_GSF_Threading_InterprocessReaderWriterLock_ExitWriteLock">ExitWriteLock()</a>. One <a href="M_GSF_Threading_InterprocessReaderWriterLock_ExitWriteLock">ExitWriteLock()</a> should be called for each <a href="M_GSF_Threading_InterprocessReaderWriterLock_EnterWriteLock">EnterWriteLock()</a> or TryEnterWriteLock(Int32).

Note that this function may wait as long as 2 * *millisecondsTimeout* since the function first waits for synchronous access to the semaphore, then waits again on an available semaphore slot.


## See Also


#### Reference
<a href="T_GSF_Threading_InterprocessReaderWriterLock">InterprocessReaderWriterLock Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />