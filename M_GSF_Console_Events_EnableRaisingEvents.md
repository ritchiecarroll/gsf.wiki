# Events.EnableRaisingEvents Method 
 

Enables the raising of console application <a href="T_GSF_Console_Events">Events</a>. Prior to calling this method, handlers must be defined for the <a href="T_GSF_Console_Events">Events</a> raised by a console application.

**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void EnableRaisingEvents()
```

**VB**<br />
``` VB
Public Shared Sub EnableRaisingEvents
```

**C++**<br />
``` C++
public:
static void EnableRaisingEvents()
```

**F#**<br />
``` F#
static member EnableRaisingEvents : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Console.Events.EnableRaisingEvents = function();
```


## Remarks
This method is currently ignored under Mono deployments.

## See Also


#### Reference
<a href="T_GSF_Console_Events">Events Class</a><br /><a href="N_GSF_Console">GSF.Console Namespace</a><br />