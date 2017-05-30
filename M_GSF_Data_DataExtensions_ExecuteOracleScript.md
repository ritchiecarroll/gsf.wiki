# DataExtensions.ExecuteOracleScript Method (IDbConnection, TextReader)
 

Executes the statements defined in the given Oracle database script.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void ExecuteOracleScript(
	this <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a> connection,
	<a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">TextReader</a> scriptReader
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub ExecuteOracleScript ( 
	connection As <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>,
	scriptReader As <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">TextReader</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void ExecuteOracleScript(
	<a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>^ connection, 
	<a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">TextReader</a>^ scriptReader
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ExecuteOracleScript : 
        connection : <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a> * 
        scriptReader : <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">TextReader</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.DataExtensions.ExecuteOracleScript = function(connection, scriptReader);
```


#### Parameters
&nbsp;<dl><dt>connection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">System.Data.IDbConnection</a><br />The connection used to execute SQL statements.</dd><dt>scriptReader</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4dtxwhby" target="_blank">System.IO.TextReader</a><br />The reader used to extract statements from the SQL script.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Data_DataExtensions">DataExtensions Class</a><br /><a href="Overload_GSF_Data_DataExtensions_ExecuteOracleScript">ExecuteOracleScript Overload</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />