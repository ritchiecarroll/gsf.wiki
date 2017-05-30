# ProcessDictionary(*TKey*, *TValue*) Properties
 

The <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> generic type exposes the following members.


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
Gets an ICollection containing the keys of the <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ProcessQueue_1_MaximumThreads">MaximumThreads</a></td><td>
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
Gets an ICollection containing the values of the <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a>.</td></tr></table>&nbsp;
<a href="#processdictionary(*tkey*,-*tvalue*)-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />