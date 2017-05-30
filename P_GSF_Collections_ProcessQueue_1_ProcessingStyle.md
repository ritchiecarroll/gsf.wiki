# ProcessQueue(*T*).ProcessingStyle Property 
 

Gets the item <a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a> for the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> (i.e., one at a time or many at once).

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a> ProcessingStyle { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property ProcessingStyle As <a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a> ProcessingStyle {
	<a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a> get ();
}
```

**F#**<br />
``` F#
abstract ProcessingStyle : <a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a> with get
override ProcessingStyle : <a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_ProcessingStyle();

```


#### Return Value
Type: <a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a><br />
OneAtATime, if the <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemFunction">ProcessItemFunction</a> is implemented.

ManyAtOnce, if the <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemsFunction">ProcessItemsFunction</a> is implemented.


## Remarks

The implemented item processing function determines the <a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a>.

If the <a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a> is ManyAtOnce, all available items in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> are presented for processing at each processing interval. If you expect items to be processed in the order in which they were received, make sure you use a synchronous <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>. Real-time <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> are inherently synchronous.


## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />