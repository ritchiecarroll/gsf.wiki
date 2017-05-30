# InterprocessLock Class
 

Defines helper methods related to inter-process locking.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Threading.InterprocessLock<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class InterprocessLock
```

**VB**<br />
``` VB
Public NotInheritable Class InterprocessLock
```

**C++**<br />
``` C++
public ref class InterprocessLock abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type InterprocessLock =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.InterprocessLock = function();

Type.createClass(
	'GSF.Threading.InterprocessLock');
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_InterprocessLock_GetNamedMutex">GetNamedMutex(Boolean)</a></td><td>
Gets a uniquely named inter-process <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> associated with the running application, typically used to detect whether an instance of the application is already running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_InterprocessLock_GetNamedMutex_1">GetNamedMutex(String)</a></td><td>
Gets a uniquely named inter-process <a href="http://msdn2.microsoft.com/en-us/library/01985e8f" target="_blank">Mutex</a> associated with the specified *name* that identifies a source object needing concurrency locking.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_InterprocessLock_GetNamedSemaphore">GetNamedSemaphore(Boolean, Int32, Int32)</a></td><td>
Gets a uniquely named inter-process <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> associated with the running application, typically used to detect whether some number of instances of the application are already running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_InterprocessLock_GetNamedSemaphore_1">GetNamedSemaphore(String, Int32, Int32)</a></td><td>
Gets a uniquely named inter-process <a href="http://msdn2.microsoft.com/en-us/library/kt3k0k2h" target="_blank">Semaphore</a> associated with the specified *name* that identifies a source object needing concurrency locking.</td></tr></table>&nbsp;
<a href="#interprocesslock-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />