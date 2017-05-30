# ProcessQueue(*T*) Constructor (ProcessQueue(*T*).ProcessItemFunctionSignature, ProcessQueue(*T*).ProcessItemsFunctionSignature, ProcessQueue(*T*).CanProcessItemFunctionSignature, IList(*T*), Double, Int32, Int32, Boolean, Boolean)
 

Allows derived classes to define their own instance, if desired.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected ProcessQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a> processItemFunction,
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a> processItemsFunction,
	<a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a> canProcessItemFunction,
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><T> processList,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> processInterval,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumThreads,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> processTimeout,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requeueOnTimeout,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requeueOnException
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	processItemFunction As <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a>,
	processItemsFunction As <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>,
	canProcessItemFunction As <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a>,
	processList As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of T),
	processInterval As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	maximumThreads As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	processTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	requeueOnTimeout As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	requeueOnException As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
protected:
ProcessQueue(
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a>^ processItemFunction, 
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>^ processItemsFunction, 
	<a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a>^ canProcessItemFunction, 
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><T>^ processList, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> processInterval, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumThreads, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> processTimeout, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requeueOnTimeout, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requeueOnException
)
```

**F#**<br />
``` F#
new : 
        processItemFunction : <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a> * 
        processItemsFunction : <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a> * 
        canProcessItemFunction : <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a> * 
        processList : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><'T> * 
        processInterval : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        maximumThreads : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        processTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        requeueOnTimeout : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        requeueOnException : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> ProcessQueue
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.ProcessQueue = function(processItemFunction, processItemsFunction, canProcessItemFunction, processList, processInterval, maximumThreads, processTimeout, requeueOnTimeout, requeueOnException);
```


#### Parameters
&nbsp;<dl><dt>processItemFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">GSF.Collections.ProcessQueue(T).ProcessItemFunctionSignature</a><br />Delegate that defines a method to process one item at a time.</dd><dt>processItemsFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">GSF.Collections.ProcessQueue(T).ProcessItemsFunctionSignature</a><br />Delegate that defines a method to process multiple items at once.</dd><dt>canProcessItemFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">GSF.Collections.ProcessQueue(T).CanProcessItemFunctionSignature</a><br />Delegate that determines if an item can currently be processed.</dd><dt>processList</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />A storage list for items to be processed.</dd><dt>processInterval</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> value which represents the process interval in milliseconds.</dd><dt>maximumThreads</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum number of threads for the queue to use.</dd><dt>processTimeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of seconds before a process should timeout.</dd><dt>requeueOnTimeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> value that indicates whether a process should requeue an item on timeout.</dd><dt>requeueOnException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> value that indicates whether a process should requeue after an exception.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1__ctor">ProcessQueue(T) Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />