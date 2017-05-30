# DataExtensions.UpdateData Method (OleDbConnection, DataTable, String)
 

Updates the underlying data of the <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a> using <a href="http://msdn2.microsoft.com/en-us/library/588b9ffa" target="_blank">OleDbConnection</a>, and returns the number of rows successfully updated.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> UpdateData(
	this <a href="http://msdn2.microsoft.com/en-us/library/588b9ffa" target="_blank">OleDbConnection</a> connection,
	<a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a> sourceData,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sourceSql
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function UpdateData ( 
	connection As <a href="http://msdn2.microsoft.com/en-us/library/588b9ffa" target="_blank">OleDbConnection</a>,
	sourceData As <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a>,
	sourceSql As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> UpdateData(
	<a href="http://msdn2.microsoft.com/en-us/library/588b9ffa" target="_blank">OleDbConnection</a>^ connection, 
	<a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a>^ sourceData, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sourceSql
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member UpdateData : 
        connection : <a href="http://msdn2.microsoft.com/en-us/library/588b9ffa" target="_blank">OleDbConnection</a> * 
        sourceData : <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a> * 
        sourceSql : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.DataExtensions.UpdateData = function(connection, sourceData, sourceSql);
```


#### Parameters
&nbsp;<dl><dt>connection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/588b9ffa" target="_blank">System.Data.OleDb.OleDbConnection</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/588b9ffa" target="_blank">OleDbConnection</a> to use for updating the underlying data source.</dd><dt>sourceData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">System.Data.DataTable</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a> used to update the underlying data source.</dd><dt>sourceSql</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The SQL statement used initially to populate the <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of rows successfully updated from the <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/588b9ffa" target="_blank">OleDbConnection</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Data_DataExtensions">DataExtensions Class</a><br /><a href="Overload_GSF_Data_DataExtensions_UpdateData">UpdateData Overload</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />