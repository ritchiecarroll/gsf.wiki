# ShutdownHandler Class
 

This class will monitor the state to the application and raise events when it detects that the application is about to shutdown.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Threading.ShutdownHandler<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class ShutdownHandler
```

**VB**<br />
``` VB
Public NotInheritable Class ShutdownHandler
```

**C++**<br />
``` C++
public ref class ShutdownHandler abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type ShutdownHandler =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ShutdownHandler = function();

Type.createClass(
	'GSF.Threading.ShutdownHandler');
```

The ShutdownHandler type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Threading_ShutdownHandler_HasShutdown">HasShutdown</a></td><td>
Gets if this process has already shut down.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Threading_ShutdownHandler_IsShuttingDown">IsShuttingDown</a></td><td>
Gets if this process is shutting down.</td></tr></table>&nbsp;
<a href="#shutdownhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_ShutdownHandler_Initialize">Initialize</a></td><td>
Initializes the shutdown handler. This is recommended to put in main loop of the program, but it is not critical.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_ShutdownHandler_InitiateSafeShutdown">InitiateSafeShutdown</a></td><td>
Requests that certain components initiate a safe shutdown.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_ShutdownHandler_TryRegisterCallback">TryRegisterCallback</a></td><td>
Attempts Registers a callback that will be called when the application is shutdown.</td></tr></table>&nbsp;
<a href="#shutdownhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />