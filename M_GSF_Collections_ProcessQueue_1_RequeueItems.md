# ProcessQueue(*T*).RequeueItems Method 
 

Requeues items into <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> according to specified requeue reason.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void RequeueItems(
	T[] items,
	<a href="T_GSF_Collections_RequeueReason">RequeueReason</a> reason
)
```

**VB**<br />
``` VB
Protected Overridable Sub RequeueItems ( 
	items As T(),
	reason As <a href="T_GSF_Collections_RequeueReason">RequeueReason</a>
)
```

**C++**<br />
``` C++
protected:
virtual void RequeueItems(
	array<T>^ items, 
	<a href="T_GSF_Collections_RequeueReason">RequeueReason</a> reason
)
```

**F#**<br />
``` F#
abstract RequeueItems : 
        items : 'T[] * 
        reason : <a href="T_GSF_Collections_RequeueReason">RequeueReason</a> -> unit 
override RequeueItems : 
        items : 'T[] * 
        reason : <a href="T_GSF_Collections_RequeueReason">RequeueReason</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function RequeueItems(items, reason);
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a>[]<br />Array of type T to be requeued.</dd><dt>reason</dt><dd>Type: <a href="T_GSF_Collections_RequeueReason">GSF.Collections.RequeueReason</a><br />The reason the object is being requeued.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />