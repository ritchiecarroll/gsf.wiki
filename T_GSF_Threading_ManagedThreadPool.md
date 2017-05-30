# ManagedThreadPool Class
 

Defines a managed thread pool


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Threading.ManagedThreadPool<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class ManagedThreadPool
```

**VB**<br />
``` VB
Public NotInheritable Class ManagedThreadPool
```

**C++**<br />
``` C++
public ref class ManagedThreadPool abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type ManagedThreadPool =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ManagedThreadPool = function();

Type.createClass(
	'GSF.Threading.ManagedThreadPool');
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_ManagedThreadPool_QueueUserWorkItem_2">QueueUserWorkItem(ParameterizedThreadStart)</a></td><td>
Queues a work item for processing on the managed thread pool</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_ManagedThreadPool_QueueUserWorkItem_4">QueueUserWorkItem(ThreadStart)</a></td><td>
Queues a work item for processing on the managed thread pool</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_ManagedThreadPool_QueueUserWorkItem_1">QueueUserWorkItem(ContextCallback, ExecutionContext)</a></td><td>
Queues a work item for processing on the managed thread pool</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_ManagedThreadPool_QueueUserWorkItem_3">QueueUserWorkItem(ParameterizedThreadStart, Object)</a></td><td>
Queues a work item for processing on the managed thread pool</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_ManagedThreadPool_QueueUserWorkItem">QueueUserWorkItem(ContextCallback, Object, ExecutionContext)</a></td><td>
Queues a work item for processing on the managed thread pool</td></tr></table>&nbsp;
<a href="#managedthreadpool-class">Back to Top</a>

## Remarks
This class works like the normal thread pool but provides the benefit of automatic tracking of queued threads through the ManagedThreads collection, returns a reference to the queued thread with the ability to dequeue and/or abort, total thread runtime and the ability to run the queued thread in an alternate execution context

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />