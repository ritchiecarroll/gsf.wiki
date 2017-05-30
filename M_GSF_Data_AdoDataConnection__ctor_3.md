# AdoDataConnection Constructor (String, Type, Type)
 

Creates and opens a new <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> from specified *connectionString*, *connectionType*, and *adapterType*.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public AdoDataConnection(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> connectionString,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> connectionType,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> adapterType
)
```

**VB**<br />
``` VB
Public Sub New ( 
	connectionString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	connectionType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	adapterType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
)
```

**C++**<br />
``` C++
public:
AdoDataConnection(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ connectionString, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ connectionType, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ adapterType
)
```

**F#**<br />
``` F#
new : 
        connectionString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        connectionType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        adapterType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> AdoDataConnection
```

**JavaScript**<br />
``` JavaScript
GSF.Data.AdoDataConnection = function(connectionString, connectionType, adapterType);
```


#### Parameters
&nbsp;<dl><dt>connectionString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Database specific ADO connection string.</dd><dt>connectionType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The ADO type used to establish the database connection.</dd><dt>adapterType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The ADO type used to load data into <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a>s.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection Class</a><br /><a href="Overload_GSF_Data_AdoDataConnection__ctor">AdoDataConnection Overload</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />