# ConcurrentIsolatedQueue(*T*) Class
 

Provides a buffer of point data where reads are isolated from writes. This class differs from <a href="T_GSF_Collections_IsolatedQueue_1">IsolatedQueue(T)</a> because writes can be concurrent. Reads on the other hand have to be externally synchronized.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Collections.ConcurrentIsolatedQueue(T)<br />
**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ConcurrentIsolatedQueue<T>
where T : class

```

**VB**<br />
``` VB
Public Class ConcurrentIsolatedQueue(Of T As Class)
```

**C++**<br />
``` C++
generic<typename T>
where T : ref class
public ref class ConcurrentIsolatedQueue
```

**F#**<br />
``` F#
type ConcurrentIsolatedQueue<'T when 'T : not struct> =  class end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:GSF.Collections.ConcurrentIsolatedQueue`1"\]</dd></dl>&nbsp;
The ConcurrentIsolatedQueue(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ConcurrentIsolatedQueue_1__ctor">ConcurrentIsolatedQueue(T)</a></td><td>
Creates an <a href="T_GSF_Collections_IsolatedQueue_1">IsolatedQueue(T)</a></td></tr></table>&nbsp;
<a href="#concurrentisolatedqueue(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ConcurrentIsolatedQueue_1_Count">Count</a></td><td>
The number of elements in the queue.</td></tr></table>&nbsp;
<a href="#concurrentisolatedqueue(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ConcurrentIsolatedQueue_1_Dequeue">Dequeue</a></td><td>
Dequeues all of the items into the provided array</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ConcurrentIsolatedQueue_1_Enqueue">Enqueue(T)</a></td><td>
Adds the provided item to the ConcurrentIsolatedQueue(T). This method is thread safe.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ConcurrentIsolatedQueue_1_Enqueue_1">Enqueue(T[], Int32, Int32)</a></td><td>
Adds the provided items to the <a href="T_GSF_Collections_IsolatedQueue_1">IsolatedQueue(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ConcurrentIsolatedQueue_1_TryDequeue">TryDequeue</a></td><td>
Attempts to dequeue the specified item from the ConcurrentIsolatedQueue(T). This method is NOT thread safe.</td></tr></table>&nbsp;
<a href="#concurrentisolatedqueue(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#concurrentisolatedqueue(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />