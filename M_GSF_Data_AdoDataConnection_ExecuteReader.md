# AdoDataConnection.ExecuteReader Method (CommandBehavior, Int32, String, Object[])
 

Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and builds a <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a>.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a> ExecuteReader(
	<a href="http://msdn2.microsoft.com/en-us/library/0x4dyb48" target="_blank">CommandBehavior</a> behavior,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> timeout,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sqlFormat,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] parameters
)
```

**VB**<br />
``` VB
Public Function ExecuteReader ( 
	behavior As <a href="http://msdn2.microsoft.com/en-us/library/0x4dyb48" target="_blank">CommandBehavior</a>,
	timeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	sqlFormat As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ParamArray parameters As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a>^ ExecuteReader(
	<a href="http://msdn2.microsoft.com/en-us/library/0x4dyb48" target="_blank">CommandBehavior</a> behavior, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> timeout, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sqlFormat, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ parameters
)
```

**F#**<br />
``` F#
member ExecuteReader : 
        behavior : <a href="http://msdn2.microsoft.com/en-us/library/0x4dyb48" target="_blank">CommandBehavior</a> * 
        timeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        sqlFormat : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        parameters : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a> 

```

**JavaScript**<br />
``` JavaScript
function ExecuteReader(behavior, timeout, sqlFormat, ... parameters);
```


#### Parameters
&nbsp;<dl><dt>behavior</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/0x4dyb48" target="_blank">System.Data.CommandBehavior</a><br />One of the <a href="http://msdn2.microsoft.com/en-us/library/0x4dyb48" target="_blank">CommandBehavior</a> values.</dd><dt>timeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The time in seconds to wait for the SQL statement to execute.</dd><dt>sqlFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Format string for the SQL statement to be executed.</dd><dt>parameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The parameter values to be used to fill in <a href="http://msdn2.microsoft.com/en-us/library/28s0y1ca" target="_blank">IDbDataParameter</a> parameters.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/sh674a6a" target="_blank">IDataReader</a> object.

## See Also


#### Reference
<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection Class</a><br /><a href="Overload_GSF_Data_AdoDataConnection_ExecuteReader">ExecuteReader Overload</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />