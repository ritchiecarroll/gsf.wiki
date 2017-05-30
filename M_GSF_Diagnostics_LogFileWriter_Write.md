# LogFileWriter.Write Method 
 

Writes the specified log to the file

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Write(
	<a href="T_GSF_Diagnostics_LogMessage">LogMessage</a> log,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> autoFlush = true
)
```

**VB**<br />
``` VB
Public Sub Write ( 
	log As <a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>,
	Optional autoFlush As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
)
```

**C++**<br />
``` C++
public:
void Write(
	<a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>^ log, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> autoFlush = true
)
```

**F#**<br />
``` F#
member Write : 
        log : <a href="T_GSF_Diagnostics_LogMessage">LogMessage</a> * 
        ?autoFlush : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _autoFlush = defaultArg autoFlush true
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
function Write(log, autoFlush);
```


#### Parameters
&nbsp;<dl><dt>log</dt><dd>Type: <a href="T_GSF_Diagnostics_LogMessage">GSF.Diagnostics.LogMessage</a><br />\[Missing <param name="log"/> documentation for "M:GSF.Diagnostics.LogFileWriter.Write(GSF.Diagnostics.LogMessage,System.Boolean)"\]</dd><dt>autoFlush (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="autoFlush"/> documentation for "M:GSF.Diagnostics.LogFileWriter.Write(GSF.Diagnostics.LogMessage,System.Boolean)"\]</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogFileWriter">LogFileWriter Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />