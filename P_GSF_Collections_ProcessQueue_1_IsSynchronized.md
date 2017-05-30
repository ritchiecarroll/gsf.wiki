# ProcessQueue(*T*).IsSynchronized Property 
 

Gets a value indicating whether access to the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is synchronized (thread safe). Always returns true for <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsSynchronized { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property IsSynchronized As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsSynchronized {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
}
```

**F#**<br />
``` F#
member IsSynchronized : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_IsSynchronized();

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true, <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is always synchronized (thread safe).

## Remarks
The <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is effectively "synchronized" since all functions SyncLock operations internally.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />