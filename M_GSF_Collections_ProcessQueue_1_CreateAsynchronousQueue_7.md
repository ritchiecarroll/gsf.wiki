# ProcessQueue(*T*).CreateAsynchronousQueue Method (ProcessQueue(*T*).ProcessItemsFunctionSignature, ProcessQueue(*T*).CanProcessItemFunctionSignature)
 

Creates a new asynchronous, bulk item <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> with the default settings: ProcessInterval = 100, MaximumThreads = 5, ProcessTimeout = Infinite, RequeueOnTimeout = False, RequeueOnException = False.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><T> CreateAsynchronousQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a> processItemsFunction,
	<a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a> canProcessItemFunction
)
```

**VB**<br />
``` VB
Public Shared Function CreateAsynchronousQueue ( 
	processItemsFunction As <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>,
	canProcessItemFunction As <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a>
) As <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(Of T)
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><T>^ CreateAsynchronousQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>^ processItemsFunction, 
	<a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a>^ canProcessItemFunction
)
```

**F#**<br />
``` F#
static member CreateAsynchronousQueue : 
        processItemsFunction : <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a> * 
        canProcessItemFunction : <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a> -> <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><'T> 

```

**JavaScript**<br />
``` JavaScript
GSF.Collections.ProcessQueue.CreateAsynchronousQueue = function(processItemsFunction, canProcessItemFunction);
```


#### Parameters
&nbsp;<dl><dt>processItemsFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">GSF.Collections.ProcessQueue(T).ProcessItemsFunctionSignature</a><br />Delegate that defines a method to process multiple items at once.</dd><dt>canProcessItemFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">GSF.Collections.ProcessQueue(T).CanProcessItemFunctionSignature</a><br />Delegate which determines whether an item can be processed.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />A ProcessQueue object based on type T.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1_CreateAsynchronousQueue">CreateAsynchronousQueue Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />