# ProcessQueue(*T*).CreateAsynchronousQueue Method (ProcessQueue(*T*).ProcessItemFunctionSignature, ProcessQueue(*T*).CanProcessItemFunctionSignature, Int32)
 

Creates a new asynchronous <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> with the default settings: ProcessInterval = 100, ProcessTimeout = Infinite, RequeueOnTimeout = False, RequeueOnException = False.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><T> CreateAsynchronousQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a> processItemFunction,
	<a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a> canProcessItemFunction,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumThreads
)
```

**VB**<br />
``` VB
Public Shared Function CreateAsynchronousQueue ( 
	processItemFunction As <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a>,
	canProcessItemFunction As <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a>,
	maximumThreads As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(Of T)
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><T>^ CreateAsynchronousQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a>^ processItemFunction, 
	<a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a>^ canProcessItemFunction, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumThreads
)
```

**F#**<br />
``` F#
static member CreateAsynchronousQueue : 
        processItemFunction : <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a> * 
        canProcessItemFunction : <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a> * 
        maximumThreads : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><'T> 

```

**JavaScript**<br />
``` JavaScript
GSF.Collections.ProcessQueue.CreateAsynchronousQueue = function(processItemFunction, canProcessItemFunction, maximumThreads);
```


#### Parameters
&nbsp;<dl><dt>processItemFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">GSF.Collections.ProcessQueue(T).ProcessItemFunctionSignature</a><br />Delegate that processes one item at a time.</dd><dt>canProcessItemFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">GSF.Collections.ProcessQueue(T).CanProcessItemFunctionSignature</a><br />Delegate which determines whether an item can be processed.</dd><dt>maximumThreads</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> value that determines the maximum number of threads used to process items.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />A ProcessQueue object based on type T.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1_CreateAsynchronousQueue">CreateAsynchronousQueue Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />