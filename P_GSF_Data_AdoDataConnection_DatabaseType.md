# AdoDataConnection.DatabaseType Property 
 

Gets or sets the type of the database underlying the <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a>.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Data_DatabaseType">DatabaseType</a> DatabaseType { get; set; }
```

**VB**<br />
``` VB
Public Property DatabaseType As <a href="T_GSF_Data_DatabaseType">DatabaseType</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Data_DatabaseType">DatabaseType</a> DatabaseType {
	<a href="T_GSF_Data_DatabaseType">DatabaseType</a> get ();
	void set (<a href="T_GSF_Data_DatabaseType">DatabaseType</a> value);
}
```

**F#**<br />
``` F#
member DatabaseType : <a href="T_GSF_Data_DatabaseType">DatabaseType</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_DatabaseType();
function set_DatabaseType(value);
```


#### Property Value
Type: <a href="T_GSF_Data_DatabaseType">DatabaseType</a>

## Remarks
This value is automatically assigned based on the adapter type specified in the data provider string, however, if the database type cannot be determined it will be set to <a href="T_GSF_Data_DatabaseType">Other</a>. In this case, if you know the behavior of your custom ADO database connection matches that of another defined database type, you can manually assign the database type to allow for database interaction interoperability.

## See Also


#### Reference
<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection Class</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />