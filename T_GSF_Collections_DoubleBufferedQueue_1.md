# DoubleBufferedQueue(*T*) Class
 

A thread-safe double-buffered queue that allows for low-contention item processing in single-producer, single-consumer scenarios.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Collections.DoubleBufferedQueue(T)<br />
**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class DoubleBufferedQueue<T>

```

**VB**<br />
``` VB
Public Class DoubleBufferedQueue(Of T)
```

**C++**<br />
``` C++
generic<typename T>
public ref class DoubleBufferedQueue
```

**F#**<br />
``` F#
type DoubleBufferedQueue<'T> =  class end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of items being queued.</dd></dl>&nbsp;
The DoubleBufferedQueue(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueue_1__ctor">DoubleBufferedQueue(T)</a></td><td>
Creates a new instance of the DoubleBufferedQueue(T) class.</td></tr></table>&nbsp;
<a href="#doublebufferedqueue(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_DoubleBufferedQueue_1_Count">Count</a></td><td>
Gets the current number of items in the queue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_DoubleBufferedQueue_1_ProcessItemsFunction">ProcessItemsFunction</a></td><td>
Gets or sets item processing function.</td></tr></table>&nbsp;
<a href="#doublebufferedqueue(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueue_1_Clear">Clear</a></td><td>
Empties the producer's buffer so that the items can no longer be consumed by the consumer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueue_1_Dequeue">Dequeue</a></td><td>
Dequeues a collection of items from the queue.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueue_1_Enqueue">Enqueue</a></td><td>
Enqueues a collection of items into the double-buffered queue.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueue_1_TryClear">TryClear</a></td><td>
Attempts to enqueue a collection of items into the double-buffered queue.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueue_1_TryDequeue">TryDequeue</a></td><td>
Attempts to dequeue a collection of items from the queue and returns the number of items left in the queue after dequeuing.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DoubleBufferedQueue_1_TryEnqueue">TryEnqueue</a></td><td>
Attempts to enqueue a collection of items into the double-buffered queue.</td></tr></table>&nbsp;
<a href="#doublebufferedqueue(*t*)-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Collections_DoubleBufferedQueue_1_ProcessException">ProcessException</a></td><td>
Event that is raised if an exception is encountered while attempting to processing an item in the <a href="T_GSF_Collections_AsyncQueue_1">AsyncQueue(T)</a>.</td></tr></table>&nbsp;
<a href="#doublebufferedqueue(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#doublebufferedqueue(*t*)-class">Back to Top</a>

## Remarks
It is not safe to use this class with multiple consumer threads. The <a href="M_GSF_Collections_DoubleBufferedQueue_1_Dequeue">Dequeue()</a> method must be called by one thread at a time, and the consumer must not access a list returned by Dequeue after its next call to Dequeue.

## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />