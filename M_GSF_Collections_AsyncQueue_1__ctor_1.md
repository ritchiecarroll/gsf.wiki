# AsyncQueue(*T*) Constructor (SynchronizedOperationType)
 

Creates a new <a href="T_GSF_Collections_AsyncQueue_1">AsyncQueue(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public AsyncQueue(
	<a href="T_GSF_Threading_SynchronizedOperationType">SynchronizedOperationType</a> synchronizedOperationType
)
```

**VB**<br />
``` VB
Public Sub New ( 
	synchronizedOperationType As <a href="T_GSF_Threading_SynchronizedOperationType">SynchronizedOperationType</a>
)
```

**C++**<br />
``` C++
public:
AsyncQueue(
	<a href="T_GSF_Threading_SynchronizedOperationType">SynchronizedOperationType</a> synchronizedOperationType
)
```

**F#**<br />
``` F#
new : 
        synchronizedOperationType : <a href="T_GSF_Threading_SynchronizedOperationType">SynchronizedOperationType</a> -> AsyncQueue
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.AsyncQueue = function(synchronizedOperationType);
```


#### Parameters
&nbsp;<dl><dt>synchronizedOperationType</dt><dd>Type: <a href="T_GSF_Threading_SynchronizedOperationType">GSF.Threading.SynchronizedOperationType</a><br />The type of synchronized operation to use to process items in the queue.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Collections_AsyncQueue_1">AsyncQueue(T) Class</a><br /><a href="Overload_GSF_Collections_AsyncQueue_1__ctor">AsyncQueue(T) Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />