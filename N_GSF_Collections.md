# GSF.Collections Namespace
 

Contains classes and type extension functions related to any fundamental collection including thread based processing queues.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_AsyncDoubleBufferedQueue_1">AsyncDoubleBufferedQueue(T)</a></td><td>
Combines <a href="T_GSF_Collections_AsyncQueue_1">AsyncQueue(T)</a> and <a href="T_GSF_Collections_DoubleBufferedQueue_1">DoubleBufferedQueue(T)</a> to provide a low-contention, double-buffered queue suitable for multiple-producer, single-consumer scenarios.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_AsyncQueue_1">AsyncQueue(T)</a></td><td>
Creates a fast, light-weight asynchronous processing queue with very low contention.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a></td><td>
Defines extension functions related to manipulation of arrays and collections.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_ConcurrentIsolatedQueue_1">ConcurrentIsolatedQueue(T)</a></td><td>
Provides a buffer of point data where reads are isolated from writes. This class differs from <a href="T_GSF_Collections_IsolatedQueue_1">IsolatedQueue(T)</a> because writes can be concurrent. Reads on the other hand have to be externally synchronized.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a></td><td>
Represents a sorted dictionary style list that supports <a href="http://msdn2.microsoft.com/en-us/library/30ft6hw7" target="_blank">IList</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_DoubleBufferedQueue_1">DoubleBufferedQueue(T)</a></td><td>
A thread-safe double-buffered queue that allows for low-contention item processing in single-producer, single-consumer scenarios.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_DoubleBufferedQueueManager_1">DoubleBufferedQueueManager(T)</a></td><td>
Manages queues to reduce contention for a multithreaded, multiple-producer, single-consumer scenario.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_DoubleBufferedQueueProducer_1">DoubleBufferedQueueProducer(T)</a></td><td>
A producer for a <a href="T_GSF_Collections_DoubleBufferedQueue_1">DoubleBufferedQueue(T)</a> which can only be used to provide items to the queue for consumption.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_DynamicObjectPool_1">DynamicObjectPool(T)</a></td><td>
Provides a thread safe queue that acts as a buffer pool.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_FileBackedDictionary_2">FileBackedDictionary(TKey, TValue)</a></td><td>
Represents a lookup table of key/value pairs backed by a file, with very little memory overhead.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_FileBackedHashSet_1">FileBackedHashSet(T)</a></td><td>
Represents a lookup table backed by a file, with very little memory overhead.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_IsolatedQueue_1">IsolatedQueue(T)</a></td><td>
Provides a buffer of point data where reads are isolated from writes. However, reads must be synchronized with other reads and writes must be synchronized with other writes.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a></td><td>
A faster and functionally equivalent implementation of <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_ListExtensions">ListExtensions</a></td><td>
Extensions for <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_PagedList_1">PagedList(T)</a></td><td>
Defines a paged list for an enumeration.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_PriorityQueue_1">PriorityQueue(T)</a></td><td>
Represents a queue of items to which priority can be assigned.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a></td><td>
Represents a thread-safe (via locking) keyed collection of items, based on <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a>, that get processed on independent threads with a consumer provided function.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a></td><td>
Represents a thread-safe (via locking) list of items, based on <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a>, that get processed on independent threads with a consumer provided function.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Collections_RollingWindow_1">RollingWindow(T)</a></td><td>
Represents a rolling window of data with FIFO semantics that will automatically truncate the data when the window size is exceeded.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Collections_SettingsCollection">SettingsCollection</a></td><td>
A collection of settings that can be represented as a string of key-value pairs for easy persistence and also provide built-in validation support for the settings.</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_GSF_Collections_ProcessQueueStatistics">ProcessQueueStatistics</a></td><td>
Represents the statistics of a <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Collections_IPagedList">IPagedList</a></td><td>
Defines an interface for <a href="T_GSF_Collections_PagedList_1">PagedList(T)</a> instances that is usable regardless of any specified type.</td></tr></table>

## Delegates
&nbsp;<table><tr><th></th><th>Delegate</th><th>Description</th></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_GSF_Collections_ProcessDictionary_2_CanProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).CanProcessItemFunctionSignature</a></td><td>
Function signature that determines if a key and value can be currently processed.</td></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a></td><td>
Function signature that defines a method to process a key and value one at a time.</td></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_GSF_Collections_ProcessQueue_1_CanProcessItemFunctionSignature">ProcessQueue(T).CanProcessItemFunctionSignature</a></td><td>
Function signature that determines if an item can be currently processed.</td></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a></td><td>
Function signature that defines a method to process items one at a time.</td></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a></td><td>
Function signature that defines a method to process multiple items at once.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a></td><td>
Enumeration of possible <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> processing styles.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Collections_QueueThreadingMode">QueueThreadingMode</a></td><td>
Enumeration of possible <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> threading modes.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Collections_RequeueMode">RequeueMode</a></td><td>
Enumeration of possible requeue modes.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Collections_RequeueReason">RequeueReason</a></td><td>
Enumeration of possible requeue reasons.</td></tr></table>&nbsp;
