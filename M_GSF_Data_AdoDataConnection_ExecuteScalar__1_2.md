# AdoDataConnection.ExecuteScalar(*T*) Method (*T*, Int32, String, Object[])
 

Executes the SQL statement using <a href="P_GSF_Data_AdoDataConnection_Connection">Connection</a>, and returns the value in the first column of the first row in the result set as type *T*, substituting *defaultValue* if <a href="http://msdn2.microsoft.com/en-us/library/3e77ezy5" target="_blank">Value</a> is retrieved.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public T ExecuteScalar<T>(
	T defaultValue,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> timeout,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sqlFormat,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] parameters
)

```

**VB**<br />
``` VB
Public Function ExecuteScalar(Of T) ( 
	defaultValue As T,
	timeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	sqlFormat As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ParamArray parameters As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
) As T
```

**C++**<br />
``` C++
public:
generic<typename T>
T ExecuteScalar(
	T defaultValue, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> timeout, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sqlFormat, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ parameters
)
```

**F#**<br />
``` F#
member ExecuteScalar : 
        defaultValue : 'T * 
        timeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        sqlFormat : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        parameters : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>defaultValue</dt><dd>Type: *T*<br />The value to be substituted if <a href="http://msdn2.microsoft.com/en-us/library/3e77ezy5" target="_blank">Value</a> is retrieved.</dd><dt>timeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The time in seconds to wait for the SQL statement to execute.</dd><dt>sqlFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Format string for the SQL statement to be executed.</dd><dt>parameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The parameter values to be used to fill in <a href="http://msdn2.microsoft.com/en-us/library/28s0y1ca" target="_blank">IDbDataParameter</a> parameters.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:GSF.Data.AdoDataConnection.ExecuteScalar``1(``0,System.Int32,System.String,System.Object[])"\]</dd></dl>

#### Return Value
Type: *T*<br />Value in the first column of the first row in the result set.

## See Also


#### Reference
<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection Class</a><br /><a href="Overload_GSF_Data_AdoDataConnection_ExecuteScalar">ExecuteScalar Overload</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />