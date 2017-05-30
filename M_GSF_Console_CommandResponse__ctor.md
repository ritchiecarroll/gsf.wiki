# CommandResponse Constructor 
 

Creates a new <a href="T_GSF_Console_CommandResponse">CommandResponse</a>.

**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommandResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> standardOutput,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> exitCode
)
```

**VB**<br />
``` VB
Public Sub New ( 
	standardOutput As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	exitCode As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
CommandResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ standardOutput, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> exitCode
)
```

**F#**<br />
``` F#
new : 
        standardOutput : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        exitCode : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> CommandResponse
```

**JavaScript**<br />
``` JavaScript
GSF.Console.CommandResponse = function(standardOutput, exitCode);
```


#### Parameters
&nbsp;<dl><dt>standardOutput</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Standard output of command process.</dd><dt>exitCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Exit code of command process.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Console_CommandResponse">CommandResponse Class</a><br /><a href="N_GSF_Console">GSF.Console Namespace</a><br />