# ProcessQueue(*T*).CreateRealTimeQueue Method (ProcessQueue(*T*).ProcessItemsFunctionSignature, ProcessQueue(*T*).CanProcessItemFunctionSignature)
 

Creates a new real-time, bulk item <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> with the default settings: ProcessTimeout = Infinite, RequeueOnTimeout = False, RequeueOnException = False.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><T> CreateRealTimeQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a> processItemsFunction,
	<a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a> canProcessItemFunction
)
```

**VB**<br />
``` VB
Public Shared Function CreateRealTimeQueue ( 
	processItemsFunction As <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>,
	canProcessItemFunction As <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a>
) As <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(Of T)
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><T>^ CreateRealTimeQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>^ processItemsFunction, 
	<a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a>^ canProcessItemFunction
)
```

**F#**<br />
``` F#
static member CreateRealTimeQueue : 
        processItemsFunction : <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a> * 
        canProcessItemFunction : <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a> -> <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><'T> 

```

**JavaScript**<br />
``` JavaScript
GSF.Collections.ProcessQueue.CreateRealTimeQueue = function(processItemsFunction, canProcessItemFunction);
```


#### Parameters
&nbsp;<dl><dt>processItemsFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">GSF.Collections.ProcessQueue(T).ProcessItemsFunctionSignature</a><br />Delegate that defines a method to process multiple items at once.</dd><dt>canProcessItemFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">GSF.Collections.ProcessQueue(T).CanProcessItemFunctionSignature</a><br />Delegate which determines whether an item can be processed.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />A ProcessQueue object based on type T.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1_CreateRealTimeQueue">CreateRealTimeQueue Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />