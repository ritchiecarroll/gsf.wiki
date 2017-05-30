# DataExtensions.ExecuteReader(*TConnection*) Method (*TConnection*, String, CommandBehavior, Int32, Object[])
 

Executes the SQL statement using <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>, and builds a <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a>.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a> ExecuteReader<TConnection>(
	this TConnection connection,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sql,
	<a href="http://msdn2.microsoft.com/en-us/library/0x4dyb48" target="_blank">CommandBehavior</a> behavior,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> timeout,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] parameters
)
where TConnection : <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ExecuteReader(Of TConnection As <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>) ( 
	connection As TConnection,
	sql As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	behavior As <a href="http://msdn2.microsoft.com/en-us/library/0x4dyb48" target="_blank">CommandBehavior</a>,
	timeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	ParamArray parameters As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename TConnection>
where TConnection : <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>
static <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a>^ ExecuteReader(
	TConnection connection, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sql, 
	<a href="http://msdn2.microsoft.com/en-us/library/0x4dyb48" target="_blank">CommandBehavior</a> behavior, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> timeout, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ parameters
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ExecuteReader : 
        connection : 'TConnection * 
        sql : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        behavior : <a href="http://msdn2.microsoft.com/en-us/library/0x4dyb48" target="_blank">CommandBehavior</a> * 
        timeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        parameters : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a>  when 'TConnection : <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>connection</dt><dd>Type: *TConnection*<br />The <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a> to use for executing the SQL statement.</dd><dt>sql</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The SQL statement to be executed.</dd><dt>behavior</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/0x4dyb48" target="_blank">System.Data.CommandBehavior</a><br />One of the <a href="http://msdn2.microsoft.com/en-us/library/0x4dyb48" target="_blank">CommandBehavior</a> values.</dd><dt>timeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The time in seconds to wait for the SQL statement to execute.</dd><dt>parameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The parameter values to be used to fill in <a href="http://msdn2.microsoft.com/en-us/library/28s0y1ca" target="_blank">IDbDataParameter</a> parameters identified by '@' prefix in *sql* expression.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TConnection</dt><dd>Type of <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a> to use.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a> object.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Data_DataExtensions">DataExtensions Class</a><br /><a href="Overload_GSF_Data_DataExtensions_ExecuteReader">ExecuteReader Overload</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />