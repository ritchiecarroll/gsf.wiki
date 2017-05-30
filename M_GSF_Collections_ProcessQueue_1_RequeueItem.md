# ProcessQueue(*T*).RequeueItem Method 
 

Requeues item into <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> according to specified requeue reason.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void RequeueItem(
	T item,
	<a href="T_GSF_Collections_RequeueReason">RequeueReason</a> reason
)
```

**VB**<br />
``` VB
Protected Overridable Sub RequeueItem ( 
	item As T,
	reason As <a href="T_GSF_Collections_RequeueReason">RequeueReason</a>
)
```

**C++**<br />
``` C++
protected:
virtual void RequeueItem(
	T item, 
	<a href="T_GSF_Collections_RequeueReason">RequeueReason</a> reason
)
```

**F#**<br />
``` F#
abstract RequeueItem : 
        item : 'T * 
        reason : <a href="T_GSF_Collections_RequeueReason">RequeueReason</a> -> unit 
override RequeueItem : 
        item : 'T * 
        reason : <a href="T_GSF_Collections_RequeueReason">RequeueReason</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function RequeueItem(item, reason);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a><br />A generic item of type T to be requeued.</dd><dt>reason</dt><dd>Type: <a href="T_GSF_Collections_RequeueReason">GSF.Collections.RequeueReason</a><br />The reason the object is being requeued.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />