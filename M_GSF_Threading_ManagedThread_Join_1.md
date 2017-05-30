# ManagedThread.Join Method (Int32)
 

Blocks the calling thread until a thread terminates or the specified time elapses, while continuing to perform standard COM and SendMessage pumping.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Join(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> millisecondsTimeout
)
```

**VB**<br />
``` VB
Public Function Join ( 
	millisecondsTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Join(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> millisecondsTimeout
)
```

**F#**<br />
``` F#
member Join : 
        millisecondsTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function Join(millisecondsTimeout);
```


#### Parameters
&nbsp;<dl><dt>millisecondsTimeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of milliseconds to wait for the thread to terminate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the thread has terminated; false if the thread has not terminated after the amount of time specified by the millisecondsTimeout parameter has elapsed.

## Remarks
This is only available for standard threads - queued threads don't have an associated thread until they are executing.

## See Also


#### Reference
<a href="T_GSF_Threading_ManagedThread">ManagedThread Class</a><br /><a href="Overload_GSF_Threading_ManagedThread_Join">Join Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />