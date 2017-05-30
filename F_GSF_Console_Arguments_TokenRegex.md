# Arguments.TokenRegex Field
 

Regular expression pattern for tokenizing a list of arguments.

**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public const <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> TokenRegex = "(?:(?<Open>")(?:[^\\"]*(?:\\.)*)*(?<Close-Open>")(?(Open)(?!))|\S)+"
```

**VB**<br />
``` VB
Public Const TokenRegex As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "(?:(?<Open>")(?:[^\\"]*(?:\\.)*)*(?<Close-Open>")(?(Open)(?!))|\S)+"
```

**C++**<br />
``` C++
public:
literal <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ TokenRegex = "(?:(?<Open>")(?:[^\\"]*(?:\\.)*)*(?<Close-Open>")(?(Open)(?!))|\S)+"
```

**F#**<br />
``` F#
static val mutable TokenRegex: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>
```

**JavaScript**<br />
``` JavaScript
var GSF.Console.Arguments.TokenRegex
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## See Also


#### Reference
<a href="T_GSF_Console_Arguments">Arguments Class</a><br /><a href="N_GSF_Console">GSF.Console Namespace</a><br />