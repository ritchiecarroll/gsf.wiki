# AdoDataConnection.ExecuteScript Method (TextReader)
 

Executes the given SQL script using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ExecuteScript(
	<a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">TextReader</a> scriptReader
)
```

**VB**<br />
``` VB
Public Sub ExecuteScript ( 
	scriptReader As <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">TextReader</a>
)
```

**C++**<br />
``` C++
public:
void ExecuteScript(
	<a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">TextReader</a>^ scriptReader
)
```

**F#**<br />
``` F#
member ExecuteScript : 
        scriptReader : <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">TextReader</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ExecuteScript(scriptReader);
```


#### Parameters
&nbsp;<dl><dt>scriptReader</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">System.IO.TextReader</a><br />The reader used to extract SQL statements to be executed.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection Class</a><br /><a href="Overload_GSF_Data_AdoDataConnection_ExecuteScript">ExecuteScript Overload</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />