# ManagedThreads Class
 

Maintains a reference to all managed threads


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Threading.ManagedThreads<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class ManagedThreads
```

**VB**<br />
``` VB
Public NotInheritable Class ManagedThreads
```

**C++**<br />
``` C++
public ref class ManagedThreads abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type ManagedThreads =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ManagedThreads = function();

Type.createClass(
	'GSF.Threading.ManagedThreads');
```

The ManagedThreads type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Threading_ManagedThreads_ActiveThreadStatus">ActiveThreadStatus</a></td><td>
Returns a descriptive status of all queued and active mananged threads</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Threading_ManagedThreads_QueuedThreads">QueuedThreads</a></td><td>
Returns a copy of the currently queued and active threads</td></tr></table>&nbsp;
<a href="#managedthreads-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_ManagedThreads_Cancel">Cancel</a></td><td>
Removes a queued thread from thread pool if still queued, if allowAbort is True aborts the thread if executing (standard or queued)</td></tr></table>&nbsp;
<a href="#managedthreads-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />