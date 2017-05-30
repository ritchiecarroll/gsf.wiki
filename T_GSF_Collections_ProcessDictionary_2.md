# ProcessDictionary(*TKey*, *TValue*) Class
 

Represents a thread-safe (via locking) keyed collection of items, based on <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a>, that get processed on independent threads with a consumer provided function.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Collections_ProcessQueue_1">GSF.Collections.ProcessQueue</a>(<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(*TKey*, *TValue*))<br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Collections.ProcessDictionary(TKey, TValue)<br />
**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ProcessDictionary<TKey, TValue> : <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><TKey, TValue>, <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>, <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>

```

**VB**<br />
``` VB
Public Class ProcessDictionary(Of TKey, TValue)
	Inherits <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(Of TKey, TValue))
	Implements <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(Of TKey, TValue), <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(Of TKey, TValue)), 
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(Of TKey, TValue)), <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
```

**C++**<br />
``` C++
generic<typename TKey, typename TValue>
public ref class ProcessDictionary : public <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><TKey, TValue>, <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>, <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
```

**F#**<br />
``` F#
type ProcessDictionary<'TKey, 'TValue> =  
    class
        inherit <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><'TKey, 'TValue>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><'TKey, 'TValue>
        interface <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><'TKey, 'TValue>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><'TKey, 'TValue>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>Type of keys used to reference process items.</dd><dt>TValue</dt><dd>Type of values to process.</dd></dl>&nbsp;
The ProcessDictionary(TKey, TValue) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2__ctor_1">ProcessDictionary(TKey, TValue)(ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature, Double, Int32, Int32, Boolean, Boolean)</a></td><td>
Creates a ProcessDictionary(TKey, TValue) based on the generic <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2__ctor_3">ProcessDictionary(TKey, TValue)(ProcessQueue(KeyValuePair(TKey, TValue)).ProcessItemsFunctionSignature, Double, Int32, Int32, Boolean, Boolean)</a></td><td>
Creates a bulk-item ProcessDictionary(TKey, TValue) based on the generic <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2__ctor">ProcessDictionary(TKey, TValue)(ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature, ProcessDictionary(TKey, TValue).CanProcessItemFunctionSignature, Double, Int32, Int32, Boolean, Boolean)</a></td><td>
Creates a ProcessDictionary(TKey, TValue) based on the generic <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2__ctor_2">ProcessDictionary(TKey, TValue)(ProcessQueue(KeyValuePair(TKey, TValue)).ProcessItemsFunctionSignature, ProcessDictionary(TKey, TValue).CanProcessItemFunctionSignature, Double, Int32, Int32, Boolean, Boolean)</a></td><td>
Creates a bulk-item ProcessDictionary(TKey, TValue) based on the generic <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> class.</td></tr></table>&nbsp;
<a href="#processdictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_CancellationToken">CancellationToken</a></td><td>
Gets the per processing thread cancellation token to check when a <a href="P_GSF_Collections_ProcessQueue_1_ProcessTimeout">ProcessTimeout</a> is specified.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessDictionary_2_CanProcessItemFunction">CanProcessItemFunction</a></td><td>
Gets or sets the user function used to determine if an item is ready to be processed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_Count">Count</a></td><td>
Gets the number of elements actually contained in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_CurrentStatistics">CurrentStatistics</a></td><td>
Gets the current run-time statistics of the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> as a single group of values.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_Enabled">Enabled</a></td><td>
Gets or sets indicator that the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is currently enabled.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Collections_ProcessDictionary_2_InternalDictionary">InternalDictionary</a></td><td>
Gets the internal sorted dictionary for direct use by derived classes.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_InternalEnumerable">InternalEnumerable</a></td><td>
Allows derived classes to access the interfaced internal <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> directly.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_InternalList">InternalList</a></td><td>
Gets the internal list for direct use by <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_IsEmpty">IsEmpty</a></td><td>
Gets a value that indicates whether the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is empty.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_IsProcessing">IsProcessing</a></td><td>
Gets indicator that the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is actively processing items.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_IsReadOnly">IsReadOnly</a></td><td>
Gets a value indicating whether the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is read-only.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_IsSynchronized">IsSynchronized</a></td><td>
Gets a value indicating whether access to the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is synchronized (thread safe). Always returns true for <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessDictionary_2_Item">Item(TKey)</a></td><td>
Gets or sets the value associated with the specified key.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_Item">Item(Int32)</a></td><td>
Gets or sets the element at the specified index.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_ItemsBeingProcessed">ItemsBeingProcessed</a></td><td>
Gets the total number of items currently being processed.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessDictionary_2_Keys">Keys</a></td><td>
Gets an ICollection containing the keys of the ProcessDictionary(TKey, TValue).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_MaximumThreads">MaximumThreads</a></td><td>
Gets or sets the maximum number of threads to process simultaneously.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessDictionary_2_Name">Name</a></td><td>
Gets the class name.
 (Overrides <a href="P_GSF_Collections_ProcessQueue_1_Name">ProcessQueue(T).Name</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_ProcessingIsRealTime">ProcessingIsRealTime</a></td><td>
Gets indicator that items will be processed in real-time.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_ProcessingStyle">ProcessingStyle</a></td><td>
Gets the item <a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a> for the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> (i.e., one at a time or many at once).
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_ProcessInterval">ProcessInterval</a></td><td>
Gets or sets the interval, in milliseconds, on which new items begin processing.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessDictionary_2_ProcessItemFunction">ProcessItemFunction</a></td><td>
Gets or sets the user function used to process items in the list one at a time.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessDictionary_2_ProcessItemsFunction">ProcessItemsFunction</a></td><td>
Gets or sets the user function used to process multiple items in the list at once.
 (Overrides <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemsFunction">ProcessQueue(T).ProcessItemsFunction</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_ProcessTimeout">ProcessTimeout</a></td><td>
Gets or sets the maximum time, in milliseconds, allowed for processing an item.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_RequeueModeOnException">RequeueModeOnException</a></td><td>
Gets or sets the mode of insertion used (prefix or suffix) when at item is placed back into the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> after an exception occurs while processing.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_RequeueModeOnTimeout">RequeueModeOnTimeout</a></td><td>
Gets or sets the mode of insertion used (prefix or suffix) when at item is placed back into the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> after processing times out.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_RequeueOnException">RequeueOnException</a></td><td>
Gets or sets whether or not to automatically place an item back into the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> if an exception occurs while processing.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_RequeueOnTimeout">RequeueOnTimeout</a></td><td>
Gets or sets whether or not to automatically place an item back into the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> if the processing times out.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_RunTime">RunTime</a></td><td>
Gets the total amount of time, in seconds, that the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> has been active.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_Status">Status</a></td><td>
Gets current status of <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_SynchronizedOperationType">SynchronizedOperationType</a></td><td>
Gets or sets the type of synchronized operation used to process items in a real-time <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_SyncRoot">SyncRoot</a></td><td>
Gets an object that can be used to synchronize access to the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_ThreadCount">ThreadCount</a></td><td>
Gets the current number of active threads.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_ThreadingMode">ThreadingMode</a></td><td>
Gets the current <a href="T_GSF_Collections_QueueThreadingMode">QueueThreadingMode</a> for the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> (i.e., synchronous or asynchronous).
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_TotalFunctionCalls">TotalFunctionCalls</a></td><td>
Gets the total number of calls to <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemFunction">ProcessItemFunction</a> or <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemsFunction">ProcessItemsFunction</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_TotalProcessedItems">TotalProcessedItems</a></td><td>
Gets the total number of items processed so far.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessDictionary_2_Values">Values</a></td><td>
Gets an ICollection containing the values of the ProcessDictionary(TKey, TValue).</td></tr></table>&nbsp;
<a href="#processdictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Add">Add(T)</a></td><td>
Adds an item to the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_Add">Add(TKey, TValue)</a></td><td>
Adds an element with the provided key and value to the ProcessDictionary(TKey, TValue).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_AddOrUpdate">AddOrUpdate(TKey, Func(TKey, TValue))</a></td><td>
Adds a key/value pair to the ProcessDictionary(TKey, TValue) if the key does not already exist, or updates a key/value pair in the ProcessDictionary(TKey, TValue) if the key already exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_AddOrUpdate_2">AddOrUpdate(TKey, TValue)</a></td><td>
Adds a key/value pair to the ProcessDictionary(TKey, TValue) if the key does not already exist, or updates a key/value pair in the ProcessDictionary(TKey, TValue) if the key already exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_AddOrUpdate_1">AddOrUpdate(TKey, Func(TKey, TValue), Func(TKey, TValue, TValue))</a></td><td>
Adds a key/value pair to the ProcessDictionary(TKey, TValue) if the key does not already exist, or updates a key/value pair in the ProcessDictionary(TKey, TValue) if the key already exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_AddOrUpdate_3">AddOrUpdate(TKey, TValue, Func(TKey, TValue, TValue))</a></td><td>
Adds a key/value pair to the ProcessDictionary(TKey, TValue) if the key does not already exist, or updates a key/value pair in the ProcessDictionary(TKey, TValue) if the key already exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_AddRange">AddRange</a></td><td>
Adds the elements of the specified collection to the end of the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_BinarySearch">BinarySearch(KeyValuePair(TKey, TValue))</a></td><td>
This function doesn't have the same meaning in the ProcessDictionary(TKey, TValue) as it does in <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, so it is marked as hidden from the editor. However it returns <a href="M_GSF_Collections_ProcessDictionary_2_IndexOfKey">IndexOfKey(TKey)</a> so that it returns a value that at least makes sense in case it gets called.
 (Overrides <a href="M_GSF_Collections_ProcessQueue_1_BinarySearch_1">ProcessQueue(T).BinarySearch(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_BinarySearch_1">BinarySearch(KeyValuePair(TKey, TValue), IComparer(KeyValuePair(TKey, TValue)))</a></td><td>
This function doesn't have the same meaning in the ProcessDictionary(TKey, TValue) as it does in <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, so it is marked as hidden from the editor. However it returns <a href="M_GSF_Collections_ProcessDictionary_2_IndexOfKey">IndexOfKey(TKey)</a> so that it returns a value that at least makes sense in case it gets called.
 (Overrides <a href="M_GSF_Collections_ProcessQueue_1_BinarySearch_2">ProcessQueue(T).BinarySearch(T, IComparer(T))</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_BinarySearch_2">BinarySearch(Int32, Int32, KeyValuePair(TKey, TValue), IComparer(KeyValuePair(TKey, TValue)))</a></td><td>
This function doesn't have the same meaning in the ProcessDictionary(TKey, TValue) as it does in <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, so it is marked as hidden from the editor. However it returns <a href="M_GSF_Collections_ProcessDictionary_2_IndexOfKey">IndexOfKey(TKey)</a> so that it returns a value that at least makes sense in case it gets called.
 (Overrides <a href="M_GSF_Collections_ProcessQueue_1_BinarySearch">ProcessQueue(T).BinarySearch(Int32, Int32, T, IComparer(T))</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_CanProcessItem">CanProcessItem</a></td><td>
Determines if an item can be processed.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_CanProcessItems">CanProcessItems</a></td><td>
Determines if all items can be processed.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Clear">Clear</a></td><td>
Removes all elements from the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Contains">Contains</a></td><td>
Determines whether an element is in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_ContainsKey">ContainsKey</a></td><td>
Determines whether the ProcessDictionary(TKey, TValue) contains an element with the specified key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_ContainsValue">ContainsValue</a></td><td>
Determines whether the ProcessDictionary(TKey, TValue) contains an element with the specified value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_ConvertAll__1">ConvertAll(TOutput)</a></td><td>
Converts the elements in the current <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> to another type, and returns a <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> containing the converted elements.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_CopyTo">CopyTo</a></td><td>
Copies the entire <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> to a compatible one-dimensional array, starting at the beginning of the target array.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_DataAdded">DataAdded</a></td><td>
Notifies queue that data was added and/or modified, so it can begin processing data.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> object.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the ProcessDictionary(TKey, TValue) object and optionally releases the managed resources.
 (Overrides <a href="M_GSF_Collections_ProcessQueue_1_Dispose_1">ProcessQueue(T).Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Exists">Exists</a></td><td>
Determines whether the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> contains elements that match the conditions defined by the specified predicate.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Find">Find</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the first occurrence within the entire <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_FindAll">FindAll</a></td><td>
Retrieves all elements that match the conditions defined by the specified predicate.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_FindIndex_2">FindIndex(Predicate(T))</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the first occurrence within the range of elements in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> that extends from the specified index to the last element.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_FindIndex_1">FindIndex(Int32, Predicate(T))</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the first occurrence within the range of elements in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> that extends from the specified index to the last element.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_FindIndex">FindIndex(Int32, Int32, Predicate(T))</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the first occurrence within the range of elements in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> that extends from the specified index to the last element.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_FindLast">FindLast</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the last occurrence within the entire <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_FindLastIndex_2">FindLastIndex(Predicate(T))</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the last occurrence within the entire <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_FindLastIndex_1">FindLastIndex(Int32, Predicate(T))</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the last occurrence within the range of elements in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> that extends from the first element to the specified index.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_FindLastIndex">FindLastIndex(Int32, Int32, Predicate(T))</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the last occurrence within the range of elements in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> that contains the specified number of elements and ends at the specified index.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Flush">Flush</a></td><td>
Blocks the current thread, if the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is active (i.e., user has called "Start" method), until all items in <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> are processed, and then stops the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_ForEach">ForEach</a></td><td>
Performs the specified action on each element of the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_GetOrAdd">GetOrAdd(TKey, Func(TKey, TValue))</a></td><td>
Adds a key/value pair to the ProcessDictionary(TKey, TValue) if the key does not already exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_GetOrAdd_1">GetOrAdd(TKey, TValue)</a></td><td>
Adds a key/value pair to the ProcessDictionary(TKey, TValue) if the key does not already exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_GetRange">GetRange</a></td><td>
Creates a shallow copy of a range of elements in the source <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_IndexOf">IndexOf(KeyValuePair(TKey, TValue))</a></td><td>
This function doesn't have the same meaning in the ProcessDictionary(TKey, TValue) as it does in <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, so it is marked as hidden from the editor. However it returns <a href="M_GSF_Collections_ProcessDictionary_2_IndexOfKey">IndexOfKey(TKey)</a> so that it returns a value that at least makes sense in case it gets called.
 (Overrides <a href="M_GSF_Collections_ProcessQueue_1_IndexOf">ProcessQueue(T).IndexOf(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_IndexOf_1">IndexOf(T, Int32)</a></td><td>
Searches for the specified object and returns the zero-based index of the first occurrence within the range of elements in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> that extends from the specified index to the last element.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_IndexOf_1">IndexOf(KeyValuePair(TKey, TValue), Int32, Int32)</a></td><td>
This function doesn't have the same meaning in the ProcessDictionary(TKey, TValue) as it does in <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, so it is marked as hidden from the editor. However it returns <a href="M_GSF_Collections_ProcessDictionary_2_IndexOfKey">IndexOfKey(TKey)</a> so that it returns a value that at least makes sense in case it gets called.
 (Overrides <a href="M_GSF_Collections_ProcessQueue_1_IndexOf_2">ProcessQueue(T).IndexOf(T, Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_IndexOfKey">IndexOfKey</a></td><td>
Searches for the specified key and returns the zero-based index within the entire ProcessDictionary(TKey, TValue).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_IndexOfValue">IndexOfValue</a></td><td>
Searches for the specified value and returns the zero-based index of the first occurrence within the entire ProcessDictionary(TKey, TValue).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Insert">Insert</a></td><td>
Inserts an element into the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> at the specified index.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_InsertRange">InsertRange</a></td><td>
Inserts the elements of a collection into the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> at the specified index.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_LastIndexOf">LastIndexOf(KeyValuePair(TKey, TValue))</a></td><td>
This function doesn't have the same meaning in the ProcessDictionary(TKey, TValue) as it does in <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, so it is marked as hidden from the editor. However it returns <a href="M_GSF_Collections_ProcessDictionary_2_IndexOfKey">IndexOfKey(TKey)</a> so that it returns a value that at least makes sense in case it gets called.
 (Overrides <a href="M_GSF_Collections_ProcessQueue_1_LastIndexOf">ProcessQueue(T).LastIndexOf(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_LastIndexOf_1">LastIndexOf(KeyValuePair(TKey, TValue), Int32)</a></td><td>
This function doesn't have the same meaning in the ProcessDictionary(TKey, TValue) as it does in <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, so it is marked as hidden from the editor. However it returns <a href="M_GSF_Collections_ProcessDictionary_2_IndexOfKey">IndexOfKey(TKey)</a> so that it returns a value that at least makes sense in case it gets called.
 (Overrides <a href="M_GSF_Collections_ProcessQueue_1_LastIndexOf_1">ProcessQueue(T).LastIndexOf(T, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_LastIndexOf_2">LastIndexOf(KeyValuePair(TKey, TValue), Int32, Int32)</a></td><td>
This function doesn't have the same meaning in the ProcessDictionary(TKey, TValue) as it does in <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, so it is marked as hidden from the editor. However it returns <a href="M_GSF_Collections_ProcessDictionary_2_IndexOfKey">IndexOfKey(TKey)</a> so that it returns a value that at least makes sense in case it gets called.
 (Overrides <a href="M_GSF_Collections_ProcessQueue_1_LastIndexOf_2">ProcessQueue(T).LastIndexOf(T, Int32, Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_OnItemProcessed">OnItemProcessed</a></td><td>
Raises the base class <a href="E_GSF_Collections_ProcessQueue_1_ItemProcessed">ItemProcessed</a> event.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_OnItemsProcessed">OnItemsProcessed</a></td><td>
Raises the base class <a href="E_GSF_Collections_ProcessQueue_1_ItemsProcessed">ItemsProcessed</a> event.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_OnItemsTimedOut">OnItemsTimedOut</a></td><td>
Raises the base class <a href="E_GSF_Collections_ProcessQueue_1_ItemsTimedOut">ItemsTimedOut</a> event.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_OnItemTimedOut">OnItemTimedOut</a></td><td>
Raises the base class <a href="E_GSF_Collections_ProcessQueue_1_ItemTimedOut">ItemTimedOut</a> event.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_OnProcessException">OnProcessException</a></td><td>
Raises the base class <a href="E_GSF_Collections_ProcessQueue_1_ProcessException">ProcessException</a> event.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_Remove">Remove(TKey)</a></td><td>
Removes the element with the specified key from the ProcessDictionary(TKey, TValue).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Remove">Remove(T)</a></td><td>
Removes the first occurrence of a specific object from the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_RemoveAll">RemoveAll</a></td><td>
Removes the all the elements that match the conditions defined by the specified predicate.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_RemoveAt">RemoveAt</a></td><td>
Removes the element at the specified index of the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_RemoveRange">RemoveRange</a></td><td>
Removes a range of elements from the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_RequeueItem">RequeueItem</a></td><td>
Requeues item into <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> according to specified requeue reason.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_RequeueItems">RequeueItems</a></td><td>
Requeues items into <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> according to specified requeue reason.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Reverse">Reverse()</a></td><td>
Reverses the order of the elements in the entire <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Reverse_1">Reverse(Int32, Int32)</a></td><td>
Reverses the order of the elements in the specified range.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_SignalDataModified">SignalDataModified</a></td><td>
Manually signals that data has been modified and processing should resume.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_Sort">Sort()</a></td><td>ProcessDictionary(TKey, TValue) is based on a <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> which is already sorted, so calling this function has no effect. As a result this function is marked as hidden from the editor.
 (Overrides <a href="M_GSF_Collections_ProcessQueue_1_Sort">ProcessQueue(T).Sort()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_Sort_1">Sort(IComparer(KeyValuePair(TKey, TValue)))</a></td><td>ProcessDictionary(TKey, TValue) is based on a <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> which is already sorted, so calling this function has no effect. As a result this function is marked as hidden from the editor.
 (Overrides <a href="M_GSF_Collections_ProcessQueue_1_Sort_1">ProcessQueue(T).Sort(IComparer(T))</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_Sort_2">Sort(Comparison(KeyValuePair(TKey, TValue)))</a></td><td>ProcessDictionary(TKey, TValue) is based on a <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> which is already sorted, so calling this function has no effect. As a result this function is marked as hidden from the editor.
 (Overrides <a href="M_GSF_Collections_ProcessQueue_1_Sort_2">ProcessQueue(T).Sort(Comparison(T))</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_Sort_3">Sort(Int32, Int32, IComparer(KeyValuePair(TKey, TValue)))</a></td><td>ProcessDictionary(TKey, TValue) is based on a <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> which is already sorted, so calling this function has no effect. As a result this function is marked as hidden from the editor.
 (Overrides <a href="M_GSF_Collections_ProcessQueue_1_Sort_3">ProcessQueue(T).Sort(Int32, Int32, IComparer(T))</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Start">Start</a></td><td>
Starts item processing.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_Stop">Stop</a></td><td>
Stops item processing.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_ToArray">ToArray</a></td><td>
Copies the elements contained in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> to a new array.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_TrueForAll">TrueForAll</a></td><td>
Determines whether every element in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> matches the conditions defined by the specified predicate.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessDictionary_2_TryGetValue">TryGetValue</a></td><td>
Gets the value associated with the specified key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ProcessQueue_1_TryTake">TryTake(T)</a></td><td>
Attempts to remove and return an object from the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr></table>&nbsp;
<a href="#processdictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Collections_ProcessQueue_1_Disposed">Disposed</a></td><td>
Occurs when the class has been disposed.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Collections_ProcessQueue_1_ItemProcessed">ItemProcessed</a></td><td>
Event that is raised after an item has been successfully processed.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Collections_ProcessQueue_1_ItemsProcessed">ItemsProcessed</a></td><td>
Event that is raised after an array of items have been successfully processed.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Collections_ProcessQueue_1_ItemsTimedOut">ItemsTimedOut</a></td><td>
Event that is raised if the processing time for an array of items exceeds the specified process timeout.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Collections_ProcessQueue_1_ItemTimedOut">ItemTimedOut</a></td><td>
Event that is raised if an item's processing time exceeds the specified process timeout.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Collections_ProcessQueue_1_ProcessException">ProcessException</a></td><td>
Event that is raised if an exception is encountered while attempting to processing an item in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.)</td></tr></table>&nbsp;
<a href="#processdictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_AllParallel__1">AllParallel(KeyValuePair(TKey, TValue))</a></td><td>
Determines whether all elements of a sequence satisfy a condition with each item being tested in parallel.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_DistinctBy__2">DistinctBy(KeyValuePair(TKey, TValue), TKey)</a></td><td>
Returns only the elements whose keys are distinct.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Majority__1">Majority(KeyValuePair(TKey, TValue))(Boolean, IEqualityComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Returns the majority value in the collection, or default type value if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Majority__1_1">Majority(KeyValuePair(TKey, TValue))(KeyValuePair(TKey, TValue), Boolean, IEqualityComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Returns the majority value in the collection, or *defaultValue* if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MajorityBy__2">MajorityBy(KeyValuePair(TKey, TValue), TKey)(Func(KeyValuePair(TKey, TValue), TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the majority value in the collection, or default type value if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MajorityBy__2_1">MajorityBy(KeyValuePair(TKey, TValue), TKey)(KeyValuePair(TKey, TValue), Func(KeyValuePair(TKey, TValue), TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the majority value in the collection, or *defaultValue* if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Max__1_1">Max(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), KeyValuePair(TKey, TValue), Int32))</a></td><td>Overloaded.  
Returns the largest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Max__1">Max(KeyValuePair(TKey, TValue))(IComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Returns the largest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MaxBy__2">MaxBy(KeyValuePair(TKey, TValue), TKey)</a></td><td>
Selects the largest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Median__1">Median(KeyValuePair(TKey, TValue))</a></td><td>
Gets the median item(s) from an enumeration, i.e., one return item for odd lengths, two for even lengths.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Min__1_1">Min(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), KeyValuePair(TKey, TValue), Int32))</a></td><td>Overloaded.  
Returns the smallest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Min__1">Min(KeyValuePair(TKey, TValue))(IComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Returns the smallest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinBy__2">MinBy(KeyValuePair(TKey, TValue), TKey)</a></td><td>
Selects the smallest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Minority__1">Minority(KeyValuePair(TKey, TValue))(Boolean, IEqualityComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Returns the minority value in the collection, or default type value if no item represents the minority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Minority__1_1">Minority(KeyValuePair(TKey, TValue))(KeyValuePair(TKey, TValue), Boolean, IEqualityComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Returns the minority value in the collection, or *defaultValue* if no item represents the minority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinorityBy__2">MinorityBy(KeyValuePair(TKey, TValue), TKey)(Func(KeyValuePair(TKey, TValue), TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the minority value in the collection, or default type value if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinorityBy__2_1">MinorityBy(KeyValuePair(TKey, TValue), TKey)(KeyValuePair(TKey, TValue), Func(KeyValuePair(TKey, TValue), TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the minority value in the collection, or *defaultValue* if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1">ToDelimitedString(KeyValuePair(TKey, TValue))()</a></td><td>Overloaded.  
Converts an enumeration to a string, using the default delimiter ("|") that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1_1">ToDelimitedString(KeyValuePair(TKey, TValue))(Char)</a></td><td>Overloaded.  
Converts an enumeration to a string that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1_2">ToDelimitedString(KeyValuePair(TKey, TValue))(String)</a></td><td>Overloaded.  
Converts an enumeration to a string that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToPagedList__1">ToPagedList(KeyValuePair(TKey, TValue))</a></td><td>
Gets a <a href="T_GSF_Collections_PagedList_1">PagedList(T)</a> to paginate *source* enumeration for a given *page* and specified *pageSize*.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr></table>&nbsp;
<a href="#processdictionary(*tkey*,-*tvalue*)-class">Back to Top</a>

## Remarks

This class acts as a strongly-typed sorted dictionary of objects to be processed.

Note that the ProcessDictionary(TKey, TValue) will not start processing until the Start method is called.

Because this ProcessDictionary(TKey, TValue) represents a dictionary style collection, all keys must be unique.

Be aware that this class is based on a <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> (i.e., a <a href="http://msdn2.microsoft.com/en-us/library/ms132319" target="_blank">SortedList(TKey, TValue)</a> that implements <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a>), and since items in this kind of list are automatically sorted, items will be processed in "sorted" order regardless of the order in which they are added to the list.

Important note about using an "Integer" as the key for this class: because the ProcessDictionary(TKey, TValue) base class must implement IList, a normal dictionary cannot be used for the base class. IDictionary implementations do not normally implement the IList interface because of ambiguity that is caused when implementing an integer key. For example, if you implement this class with a key of type "Integer," you will not be able to access items in the ProcessDictionary(TKey, TValue) by index without "casting" the ProcessDictionary(TKey, TValue) as IList. This is because the Item property in both the IDictionary and IList would have the same parameters (see the <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> class for more details.).


## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />