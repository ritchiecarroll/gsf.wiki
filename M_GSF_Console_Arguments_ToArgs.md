# Arguments.ToArgs Method 
 

Provides an array of arguments parsed from the given command using parsing rules similar to those used in POSIX environments.

**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] ToArgs(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> command
)
```

**VB**<br />
``` VB
Public Shared Function ToArgs ( 
	command As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ ToArgs(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ command
)
```

**F#**<br />
``` F#
static member ToArgs : 
        command : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.Console.Arguments.ToArgs = function(command);
```


#### Parameters
&nbsp;<dl><dt>command</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The command to be parsed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]<br />An array of arguments.

## See Also


#### Reference
<a href="T_GSF_Console_Arguments">Arguments Class</a><br /><a href="N_GSF_Console">GSF.Console Namespace</a><br />