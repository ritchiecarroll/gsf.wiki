# DataExtensions.CreateParameterizedCommand Method 
 

Creates and returns a parameterized <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a>. Parameter names are embedded in the SQL statement passed as a parameter to this method.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> CreateParameterizedCommand(
	this <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a> connection,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sql,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] values
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function CreateParameterizedCommand ( 
	connection As <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>,
	sql As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ParamArray values As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a>^ CreateParameterizedCommand(
	<a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>^ connection, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sql, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ values
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member CreateParameterizedCommand : 
        connection : <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a> * 
        sql : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        values : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.DataExtensions.CreateParameterizedCommand = function(connection, sql, ... values);
```


#### Parameters
&nbsp;<dl><dt>connection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">System.Data.IDbConnection</a><br />The database connection.</dd><dt>sql</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The SQL statement.</dd><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The values for the parameters of the <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> in the order that they appear in the SQL statement.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a><br />The fully populated parameterized command.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Number of <a href="http://msdn2.microsoft.com/en-us/library/28s0y1ca" target="_blank">IDbDataParameter</a> arguments in *sql* expression, identified by '@', do not match number of supplied parameter *values*.</td></tr></table>

## Remarks

This method does very rudimentary parsing of the SQL statement so parameter names should start with the '@' character and should be surrounded by either spaces, parentheses, or commas.

Do not use the same parameter name twice in the expression so that each parameter, identified by '@', will have a corresponding value.


## See Also


#### Reference
<a href="T_GSF_Data_DataExtensions">DataExtensions Class</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />