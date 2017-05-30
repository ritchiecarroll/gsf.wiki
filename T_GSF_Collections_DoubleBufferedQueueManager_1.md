# DoubleBufferedQueueManager(*T*) Class
 

Manages queues to reduce contention for a multithreaded, multiple-producer, single-consumer scenario.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Collections.DoubleBufferedQueueManager(T)<br />
**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class DoubleBufferedQueueManager<T>

```

**VB**<br />
``` VB
Public Class DoubleBufferedQueueManager(Of T)
```

**C++**<br />
``` C++
generic<typename T>
public ref class DoubleBufferedQueueManager
```

**F#**<br />
``` F#
type DoubleBufferedQueueManager<'T> =  class end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The types of items to be queued.</dd></dl>&nbsp;
The DoubleBufferedQueueManager(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueueManager_1__ctor">DoubleBufferedQueueManager(T)()</a></td><td>
Creates a new instance of the DoubleBufferedQueueManager(T) class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueueManager_1__ctor_1">DoubleBufferedQueueManager(T)(Action)</a></td><td>
Creates a new instance of the DoubleBufferedQueueManager(T) class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueueManager_1__ctor_3">DoubleBufferedQueueManager(T)(Action(IList(T)))</a></td><td>
Creates a new instance of the DoubleBufferedQueueManager(T) class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueueManager_1__ctor_2">DoubleBufferedQueueManager(T)(Action, Action(Exception))</a></td><td>
Creates a new instance of the DoubleBufferedQueueManager(T) class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueueManager_1__ctor_4">DoubleBufferedQueueManager(T)(Action(IList(T)), Action(Exception))</a></td><td>
Creates a new instance of the DoubleBufferedQueueManager(T) class.</td></tr></table>&nbsp;
<a href="#doublebufferedqueuemanager(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_DoubleBufferedQueueManager_1_ItemsLeft">ItemsLeft</a></td><td>
Gets a flag that indicates whether there are any items left to be consumed after the last call to <a href="M_GSF_Collections_DoubleBufferedQueueManager_1_Dequeue">Dequeue()</a>.</td></tr></table>&nbsp;
<a href="#doublebufferedqueuemanager(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueueManager_1_Dequeue">Dequeue</a></td><td>
Dequeues a list of items produced by the <a href="T_GSF_Collections_DoubleBufferedQueueProducer_1">DoubleBufferedQueueProducer(T)</a>s.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueueManager_1_GetProducer">GetProducer</a></td><td>
Creates a producer used to produce items to the consumer of this DoubleBufferedQueueManager(T).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#doublebufferedqueuemanager(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#doublebufferedqueuemanager(*t*)-class">Back to Top</a>

## Remarks
For best results, each thread that is producing items to the consumer should call <a href="M_GSF_Collections_DoubleBufferedQueueManager_1_GetProducer">GetProducer()</a> to receive a producer object that will not contend with any other producer. The consumer should either provide a handler to process the queued items or poll the manager by calling <a href="M_GSF_Collections_DoubleBufferedQueueManager_1_Dequeue">Dequeue()</a> (not both!). It is not safe to use this class with multiple consumer threads.

## Remarks
It is not safe to use this class with multiple consumer threads. The list returned by <a href="M_GSF_Collections_DoubleBufferedQueueManager_1_Dequeue">Dequeue()</a> is not thread-safe and is reused on each Dequeue operation, so no other thread should access the list while another thread is calling Dequeue.

## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />