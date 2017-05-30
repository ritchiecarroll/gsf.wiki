# DoubleBufferedQueueProducer(*T*).Produce Method 
 

Produces a collection of items to be processed by the consumer.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Produce(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> items
)
```

**VB**<br />
``` VB
Public Sub Produce ( 
	items As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
)
```

**C++**<br />
``` C++
public:
void Produce(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ items
)
```

**F#**<br />
``` F#
member Produce : 
        items : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Produce(items);
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Collections_DoubleBufferedQueueProducer_1">*T*</a>)<br />The collection of items to be enqueued.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Collections_DoubleBufferedQueueProducer_1">DoubleBufferedQueueProducer(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />