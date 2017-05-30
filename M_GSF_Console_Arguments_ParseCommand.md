# Arguments.ParseCommand Method 
 

This function can be used to parse a single parameterized string and turn it into an array of parameters.

**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] ParseCommand(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> command
)
```

**VB**<br />
``` VB
Public Shared Function ParseCommand ( 
	command As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ ParseCommand(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ command
)
```

**F#**<br />
``` F#
static member ParseCommand : 
        command : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.Console.Arguments.ParseCommand = function(command);
```


#### Parameters
&nbsp;<dl><dt>command</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String of parameters.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]<br />Array of parameters.

## See Also


#### Reference
<a href="T_GSF_Console_Arguments">Arguments Class</a><br /><a href="N_GSF_Console">GSF.Console Namespace</a><br />