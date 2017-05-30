# Common.IsMono Field
 

Determines if the code base is currently running under Mono.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsMono
```

**VB**<br />
``` VB
Public Shared IsMono As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsMono
```

**F#**<br />
``` F#
static val mutable IsMono: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>
```

**JavaScript**<br />
``` JavaScript
var GSF.Common.IsMono
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
This property can be used to make a run-time determination if Windows or Mono based .NET is being used. However, it is highly recommended to use the MONO compiler directive wherever possible instead of determining this at run-time.

## See Also


#### Reference
<a href="T_GSF_Common">Common Class</a><br /><a href="N_GSF">GSF Namespace</a><br />