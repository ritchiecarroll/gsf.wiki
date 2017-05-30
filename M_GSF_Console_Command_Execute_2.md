# Command.Execute Method (String, String, String, String, Int32)
 

Executes a command line operation and returns `true` if there was no standard error reported.

**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Execute(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fileName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> arguments,
	out <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> standardOutput,
	out <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> standardError,
	out <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> exitCode
)
```

**VB**<br />
``` VB
Public Shared Function Execute ( 
	fileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	arguments As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef standardOutput As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef standardError As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef exitCode As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Execute(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fileName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ arguments, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^% standardOutput, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^% standardError, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% exitCode
)
```

**F#**<br />
``` F#
static member Execute : 
        fileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        arguments : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        standardOutput : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> byref * 
        standardError : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> byref * 
        exitCode : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Console.Command.Execute = function(fileName, arguments, standardOutput, standardError, exitCode);
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Command line file name to execute.</dd><dt>arguments</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Command line arguments to use, if any.</dd><dt>standardOutput</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Any standard output reported by the command line operation.</dd><dt>standardError</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Any standard error reported by the command line operation.</dd><dt>exitCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Exit code of the process, assuming process successfully completed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if there was no standard error reported; otherwise, `false`.

## Remarks
This function waits indefinitely for the command line operation to complete.

## See Also


#### Reference
<a href="T_GSF_Console_Command">Command Class</a><br /><a href="Overload_GSF_Console_Command_Execute">Execute Overload</a><br /><a href="N_GSF_Console">GSF.Console Namespace</a><br />