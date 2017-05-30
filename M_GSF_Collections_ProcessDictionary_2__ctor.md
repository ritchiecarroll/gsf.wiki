# ProcessDictionary(*TKey*, *TValue*) Constructor (ProcessDictionary(*TKey*, *TValue*).ProcessItemFunctionSignature, ProcessDictionary(*TKey*, *TValue*).CanProcessItemFunctionSignature, Double, Int32, Int32, Boolean, Boolean)
 

Creates a <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> based on the generic <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ProcessDictionary(
	<a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a> processItemFunction,
	<a href="T_GSF_Collections_ProcessDictionary_2_CanProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).CanProcessItemFunctionSignature</a> canProcessItemFunction = null,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> processInterval = 100,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumThreads = 5,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> processTimeout = -1,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requeueOnTimeout = false,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requeueOnException = false
)
```

**VB**<br />
``` VB
Public Sub New ( 
	processItemFunction As <a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a>,
	Optional canProcessItemFunction As <a href="T_GSF_Collections_ProcessDictionary_2_CanProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).CanProcessItemFunctionSignature</a> = Nothing,
	Optional processInterval As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 100,
	Optional maximumThreads As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 5,
	Optional processTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = -1,
	Optional requeueOnTimeout As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false,
	Optional requeueOnException As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
)
```

**C++**<br />
``` C++
public:
ProcessDictionary(
	<a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a>^ processItemFunction, 
	<a href="T_GSF_Collections_ProcessDictionary_2_CanProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).CanProcessItemFunctionSignature</a>^ canProcessItemFunction = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> processInterval = 100, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumThreads = 5, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> processTimeout = -1, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requeueOnTimeout = false, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requeueOnException = false
)
```

**F#**<br />
``` F#
new : 
        processItemFunction : <a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a> * 
        ?canProcessItemFunction : <a href="T_GSF_Collections_ProcessDictionary_2_CanProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).CanProcessItemFunctionSignature</a> * 
        ?processInterval : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?maximumThreads : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?processTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?requeueOnTimeout : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?requeueOnException : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _canProcessItemFunction = defaultArg canProcessItemFunction null
        let _processInterval = defaultArg processInterval 100
        let _maximumThreads = defaultArg maximumThreads 5
        let _processTimeout = defaultArg processTimeout -1
        let _requeueOnTimeout = defaultArg requeueOnTimeout false
        let _requeueOnException = defaultArg requeueOnException false
*)
-> ProcessDictionary
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.ProcessDictionary = function(processItemFunction, canProcessItemFunction, processInterval, maximumThreads, processTimeout, requeueOnTimeout, requeueOnException);
```


#### Parameters
&nbsp;<dl><dt>processItemFunction</dt><dd>Type: <a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">GSF.Collections.ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a><br />A delegate <a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a> that defines a function signature to process a key and value one at a time.</dd><dt>canProcessItemFunction (Optional)</dt><dd>Type: <a href="T_GSF_Collections_ProcessDictionary_2_CanProcessItemFunctionSignature">GSF.Collections.ProcessDictionary(TKey, TValue).CanProcessItemFunctionSignature</a><br />A delegate <a href="T_GSF_Collections_ProcessDictionary_2_CanProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).CanProcessItemFunctionSignature</a> that determines if a key and value can currently be processed.</dd><dt>processInterval (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> which represents the process interval.</dd><dt>maximumThreads (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> that represents the max number of threads to use.</dd><dt>processTimeout (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> that represents the amount of time before a process times out.</dd><dt>requeueOnTimeout (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> value that indicates whether the process should requeue the item after a timeout.</dd><dt>requeueOnException (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> value that indicates whether the process should requeue the item after an exception.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue) Class</a><br /><a href="Overload_GSF_Collections_ProcessDictionary_2__ctor">ProcessDictionary(TKey, TValue) Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />