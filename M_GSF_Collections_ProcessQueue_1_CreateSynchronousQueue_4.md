# ProcessQueue(*T*).CreateSynchronousQueue Method (ProcessQueue(*T*).ProcessItemsFunctionSignature)
 

Creates a new synchronous, bulk item <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> (i.e., single process thread) with the default settings: ProcessInterval = 100, ProcessTimeout = Infinite, RequeueOnTimeout = False, RequeueOnException = False.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><T> CreateSynchronousQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a> processItemsFunction
)
```

**VB**<br />
``` VB
Public Shared Function CreateSynchronousQueue ( 
	processItemsFunction As <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>
) As <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(Of T)
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><T>^ CreateSynchronousQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>^ processItemsFunction
)
```

**F#**<br />
``` F#
static member CreateSynchronousQueue : 
        processItemsFunction : <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a> -> <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><'T> 

```

**JavaScript**<br />
``` JavaScript
GSF.Collections.ProcessQueue.CreateSynchronousQueue = function(processItemsFunction);
```


#### Parameters
&nbsp;<dl><dt>processItemsFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">GSF.Collections.ProcessQueue(T).ProcessItemsFunctionSignature</a><br />Delegate that defines a method to process multiple items at once.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />A ProcessQueue object based on type T.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1_CreateSynchronousQueue">CreateSynchronousQueue Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />