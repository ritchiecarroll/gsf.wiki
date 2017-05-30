# ReaderWriterSpinLock.ExitReadLock Method 
 

Exits read mode.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ExitReadLock()
```

**VB**<br />
``` VB
Public Sub ExitReadLock
```

**C++**<br />
``` C++
public:
void ExitReadLock()
```

**F#**<br />
``` F#
member ExitReadLock : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function ExitReadLock();
```


## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Cannot exit read lock when there are no readers.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Threading_ReaderWriterSpinLock">ReaderWriterSpinLock Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />