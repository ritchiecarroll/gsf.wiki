# ShutdownHandler.TryRegisterCallback Method 
 

Attempts Registers a callback that will be called when the application is shutdown.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryRegisterCallback(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> callback,
	<a href="T_GSF_Threading_ShutdownHandlerOrder">ShutdownHandlerOrder</a> shutdownOrder = <a href="T_GSF_Threading_ShutdownHandlerOrder">ShutdownHandlerOrder</a>.Default
)
```

**VB**<br />
``` VB
Public Shared Function TryRegisterCallback ( 
	callback As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>,
	Optional shutdownOrder As <a href="T_GSF_Threading_ShutdownHandlerOrder">ShutdownHandlerOrder</a> = <a href="T_GSF_Threading_ShutdownHandlerOrder">ShutdownHandlerOrder</a>.Default
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryRegisterCallback(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ callback, 
	<a href="T_GSF_Threading_ShutdownHandlerOrder">ShutdownHandlerOrder</a> shutdownOrder = <a href="T_GSF_Threading_ShutdownHandlerOrder">ShutdownHandlerOrder</a>::Default
)
```

**F#**<br />
``` F#
static member TryRegisterCallback : 
        callback : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> * 
        ?shutdownOrder : <a href="T_GSF_Threading_ShutdownHandlerOrder">ShutdownHandlerOrder</a> 
(* Defaults:
        let _shutdownOrder = defaultArg shutdownOrder <a href="T_GSF_Threading_ShutdownHandlerOrder">ShutdownHandlerOrder</a>.Default
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ShutdownHandler.TryRegisterCallback = function(callback, shutdownOrder);
```


#### Parameters
&nbsp;<dl><dt>callback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />the callback when the shutdown occurs</dd><dt>shutdownOrder (Optional)</dt><dd>Type: <a href="T_GSF_Threading_ShutdownHandlerOrder">GSF.Threading.ShutdownHandlerOrder</a><br />the order that the callback will occur.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.Threading.ShutdownHandler.TryRegisterCallback(System.Action,GSF.Threading.ShutdownHandlerOrder)"\]

## See Also


#### Reference
<a href="T_GSF_Threading_ShutdownHandler">ShutdownHandler Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />