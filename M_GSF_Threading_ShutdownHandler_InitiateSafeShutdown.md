# ShutdownHandler.InitiateSafeShutdown Method 
 

Requests that certain components initiate a safe shutdown.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)]
public static void InitiateSafeShutdown()
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>
Public Shared Sub InitiateSafeShutdown
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Advanced)]
static void InitiateSafeShutdown()
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>]
static member InitiateSafeShutdown : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ShutdownHandler.InitiateSafeShutdown = function();
```


## Remarks
This method should only be called when the main thread exits. Calling this outside of the application exiting could result in unpredictable behavior.

## See Also


#### Reference
<a href="T_GSF_Threading_ShutdownHandler">ShutdownHandler Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />