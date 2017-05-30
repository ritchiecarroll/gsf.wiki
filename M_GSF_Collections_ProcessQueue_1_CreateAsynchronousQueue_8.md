# ProcessQueue(*T*).CreateAsynchronousQueue Method (ProcessQueue(*T*).ProcessItemsFunctionSignature, ProcessQueue(*T*).CanProcessItemFunctionSignature, Double, Int32, Int32, Boolean, Boolean)
 

Creates a new asynchronous, bulk item <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> using specified settings.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><T> CreateAsynchronousQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a> processItemsFunction,
	<a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a> canProcessItemFunction,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> processInterval,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumThreads,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> processTimeout,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requeueOnTimeout,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requeueOnException
)
```

**VB**<br />
``` VB
Public Shared Function CreateAsynchronousQueue ( 
	processItemsFunction As <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>,
	canProcessItemFunction As <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a>,
	processInterval As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	maximumThreads As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	processTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	requeueOnTimeout As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	requeueOnException As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(Of T)
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><T>^ CreateAsynchronousQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>^ processItemsFunction, 
	<a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a>^ canProcessItemFunction, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> processInterval, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumThreads, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> processTimeout, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requeueOnTimeout, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requeueOnException
)
```

**F#**<br />
``` F#
static member CreateAsynchronousQueue : 
        processItemsFunction : <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a> * 
        canProcessItemFunction : <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a> * 
        processInterval : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        maximumThreads : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        processTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        requeueOnTimeout : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        requeueOnException : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><'T> 

```

**JavaScript**<br />
``` JavaScript
GSF.Collections.ProcessQueue.CreateAsynchronousQueue = function(processItemsFunction, canProcessItemFunction, processInterval, maximumThreads, processTimeout, requeueOnTimeout, requeueOnException);
```


#### Parameters
&nbsp;<dl><dt>processItemsFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">GSF.Collections.ProcessQueue(T).ProcessItemsFunctionSignature</a><br />Delegate that defines a method to process multiple items at once.</dd><dt>canProcessItemFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">GSF.Collections.ProcessQueue(T).CanProcessItemFunctionSignature</a><br />Delegate which determines whether an item can be processed.</dd><dt>processInterval</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> value which represents the process interval in milliseconds.</dd><dt>maximumThreads</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> value that determines the maximum number of threads used to process items.</dd><dt>processTimeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of seconds before a process should timeout.</dd><dt>requeueOnTimeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> value that indicates whether a process should requeue an item on timeout.</dd><dt>requeueOnException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> value that indicates whether a process should requeue after an exception.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />A ProcessQueue object based on type T.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1_CreateAsynchronousQueue">CreateAsynchronousQueue Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />