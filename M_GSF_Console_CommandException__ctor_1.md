# CommandException Constructor (String, Boolean, Int32, Exception)
 

Creates a new <a href="T_GSF_Console_CommandException">CommandException</a> with the specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommandException(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> message,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> processCompleted,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> exitCode,
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> innerException = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	message As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	processCompleted As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	exitCode As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	Optional innerException As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> = Nothing
)
```

**C++**<br />
``` C++
public:
CommandException(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ message, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> processCompleted, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> exitCode, 
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ innerException = nullptr
)
```

**F#**<br />
``` F#
new : 
        message : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        processCompleted : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        exitCode : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?innerException : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> 
(* Defaults:
        let _innerException = defaultArg innerException null
*)
-> CommandException
```

**JavaScript**<br />
``` JavaScript
GSF.Console.CommandException = function(message, processCompleted, exitCode, innerException);
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The error message that explains the reason for the exception.</dd><dt>processCompleted</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag that determines if the source of command exception completed processing.</dd><dt>exitCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Exit code of command process, assuming process successfully completed.</dd><dt>innerException (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The exception that is the cause of the current exception, or a null reference if no inner exception is specified.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Console_CommandException">CommandException Class</a><br /><a href="Overload_GSF_Console_CommandException__ctor">CommandException Overload</a><br /><a href="N_GSF_Console">GSF.Console Namespace</a><br />