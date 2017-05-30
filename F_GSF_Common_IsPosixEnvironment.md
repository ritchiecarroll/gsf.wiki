# Common.IsPosixEnvironment Field
 

Determines if the current system is a POSIX style environment.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static readonly <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsPosixEnvironment
```

**VB**<br />
``` VB
Public Shared ReadOnly IsPosixEnvironment As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static initonly <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsPosixEnvironment
```

**F#**<br />
``` F#
static val IsPosixEnvironment: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>
```

**JavaScript**<br />
``` JavaScript
var GSF.Common.IsPosixEnvironment
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks

Since a .NET application compiled under Mono can run under both Windows and Unix style platforms, you can use this property to easily determine the current operating environment.

This property will return `true` for both MacOSX and Unix environments. Use the Platform property of the <a href="http://msdn2.microsoft.com/en-us/library/wsa4tkzb" target="_blank">OSVersion</a> to determine more specific platform type, e.g., MacOSX or Unix. Note that all flavors of Linux will show up as <a href="http://msdn2.microsoft.com/en-us/library/3a8hyw88" target="_blank">Unix</a>.


## See Also


#### Reference
<a href="T_GSF_Common">Common Class</a><br /><a href="N_GSF">GSF Namespace</a><br />