# DataExtensions.SQLEncode Method 
 

Performs SQL encoding on given SQL string.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> SQLEncode(
	this <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sql,
	<a href="T_GSF_Data_DatabaseType">DatabaseType</a> databaseType = <a href="T_GSF_Data_DatabaseType">DatabaseType</a>.Other
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function SQLEncode ( 
	sql As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional databaseType As <a href="T_GSF_Data_DatabaseType">DatabaseType</a> = <a href="T_GSF_Data_DatabaseType">DatabaseType</a>.Other
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ SQLEncode(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sql, 
	<a href="T_GSF_Data_DatabaseType">DatabaseType</a> databaseType = <a href="T_GSF_Data_DatabaseType">DatabaseType</a>::Other
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member SQLEncode : 
        sql : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?databaseType : <a href="T_GSF_Data_DatabaseType">DatabaseType</a> 
(* Defaults:
        let _databaseType = defaultArg databaseType <a href="T_GSF_Data_DatabaseType">DatabaseType</a>.Other
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.DataExtensions.SQLEncode = function(sql, databaseType);
```


#### Parameters
&nbsp;<dl><dt>sql</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string on which SQL encoding is to be performed.</dd><dt>databaseType (Optional)</dt><dd>Type: <a href="T_GSF_Data_DatabaseType">GSF.Data.DatabaseType</a><br />Database type for the SQL encoding.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The SQL encoded string.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Data_DataExtensions">DataExtensions Class</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />