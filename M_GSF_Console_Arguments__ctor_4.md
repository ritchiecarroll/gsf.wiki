# Arguments Constructor (String, String, Boolean)
 

Initializes a new instance of the <a href="T_GSF_Console_Arguments">Arguments</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Arguments(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> commandLine,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> orderedArgID,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> skipFirstArgument
)
```

**VB**<br />
``` VB
Public Sub New ( 
	commandLine As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	orderedArgID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	skipFirstArgument As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
Arguments(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ commandLine, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ orderedArgID, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> skipFirstArgument
)
```

**F#**<br />
``` F#
new : 
        commandLine : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        orderedArgID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        skipFirstArgument : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> Arguments
```

**JavaScript**<br />
``` JavaScript
GSF.Console.Arguments = function(commandLine, orderedArgID, skipFirstArgument);
```


#### Parameters
&nbsp;<dl><dt>commandLine</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The command-line command to be parsed.</dd><dt>orderedArgID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The prefix to be used in the identifier of ordered arguments.</dd><dt>skipFirstArgument</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the first argument in the command-line command is to be skipped from being processed; otherwise false.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Console_Arguments">Arguments Class</a><br /><a href="Overload_GSF_Console_Arguments__ctor">Arguments Overload</a><br /><a href="N_GSF_Console">GSF.Console Namespace</a><br />