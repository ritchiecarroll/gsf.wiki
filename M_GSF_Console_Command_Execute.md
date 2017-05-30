# Command.Execute Method (String, String, Int32)
 

Executes a command line operation and returns its standard output and exit code or throws an exception with the standard error.

**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Console_CommandResponse">CommandResponse</a> Execute(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fileName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> arguments = null,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> timeout = -1
)
```

**VB**<br />
``` VB
Public Shared Function Execute ( 
	fileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional arguments As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional timeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = -1
) As <a href="T_GSF_Console_CommandResponse">CommandResponse</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Console_CommandResponse">CommandResponse</a>^ Execute(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fileName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ arguments = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> timeout = -1
)
```

**F#**<br />
``` F#
static member Execute : 
        fileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?arguments : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?timeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _arguments = defaultArg arguments null
        let _timeout = defaultArg timeout -1
*)
-> <a href="T_GSF_Console_CommandResponse">CommandResponse</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Console.Command.Execute = function(fileName, arguments, timeout);
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Command line file name to execute.</dd><dt>arguments (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Command line arguments to use, if any.</dd><dt>timeout (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Timeout, in milliseconds, to wait for command line operation to complete.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Console_CommandResponse">CommandResponse</a><br />A <a href="T_GSF_Console_CommandResponse">CommandResponse</a> containing the standard output received from command and the exit code.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="T_GSF_Console_CommandException">CommandException</a></td><td>Exception occurs when executed command process reports standard error output or process times-out.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Console_Command">Command Class</a><br /><a href="Overload_GSF_Console_Command_Execute">Execute Overload</a><br /><a href="N_GSF_Console">GSF.Console Namespace</a><br />