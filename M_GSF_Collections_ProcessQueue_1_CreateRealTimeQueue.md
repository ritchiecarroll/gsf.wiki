# ProcessQueue(*T*).CreateRealTimeQueue Method (ProcessQueue(*T*).ProcessItemFunctionSignature)
 

Creates a new real-time <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> with the default settings: ProcessTimeout = Infinite, RequeueOnTimeout = False, RequeueOnException = False.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><T> CreateRealTimeQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a> processItemFunction
)
```

**VB**<br />
``` VB
Public Shared Function CreateRealTimeQueue ( 
	processItemFunction As <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a>
) As <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(Of T)
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><T>^ CreateRealTimeQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a>^ processItemFunction
)
```

**F#**<br />
``` F#
static member CreateRealTimeQueue : 
        processItemFunction : <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a> -> <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><'T> 

```

**JavaScript**<br />
``` JavaScript
GSF.Collections.ProcessQueue.CreateRealTimeQueue = function(processItemFunction);
```


#### Parameters
&nbsp;<dl><dt>processItemFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">GSF.Collections.ProcessQueue(T).ProcessItemFunctionSignature</a><br />Delegate that processes one item at a time.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />A ProcessQueue object based on type T.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1_CreateRealTimeQueue">CreateRealTimeQueue Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />