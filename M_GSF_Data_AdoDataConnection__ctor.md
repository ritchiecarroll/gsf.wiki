# AdoDataConnection Constructor (IDbConnection, Type, Boolean)
 

Creates a new <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> from specified *connection* and *adapterType*.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public AdoDataConnection(
	<a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a> connection,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> adapterType,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> disposeConnection
)
```

**VB**<br />
``` VB
Public Sub New ( 
	connection As <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>,
	adapterType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	disposeConnection As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
AdoDataConnection(
	<a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a>^ connection, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ adapterType, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> disposeConnection
)
```

**F#**<br />
``` F#
new : 
        connection : <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">IDbConnection</a> * 
        adapterType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        disposeConnection : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> AdoDataConnection
```

**JavaScript**<br />
``` JavaScript
GSF.Data.AdoDataConnection = function(connection, adapterType, disposeConnection);
```


#### Parameters
&nbsp;<dl><dt>connection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bs16hf60" target="_blank">System.Data.IDbConnection</a><br />The database connection.</dd><dt>adapterType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The ADO type used to load data into <a href="http://msdn2.microsoft.com/en-us/library/9186hy08" target="_blank">DataTable</a>s.</dd><dt>disposeConnection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True if the database connection should be closed when the <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> is disposed; false otherwise.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection Class</a><br /><a href="Overload_GSF_Data_AdoDataConnection__ctor">AdoDataConnection Overload</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />