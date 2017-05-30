# AmendExpressionAttribute.TargetDatabaseType Property 
 

Gets target <a href="T_GSF_Data_DatabaseType">DatabaseType</a> for amendment application.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="T_GSF_Data_DatabaseType">DatabaseType</a>> TargetDatabaseType { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property TargetDatabaseType As <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(Of <a href="T_GSF_Data_DatabaseType">DatabaseType</a>)
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="T_GSF_Data_DatabaseType">DatabaseType</a>> TargetDatabaseType {
	<a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="T_GSF_Data_DatabaseType">DatabaseType</a>> get ();
}
```

**F#**<br />
``` F#
member TargetDatabaseType : <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="T_GSF_Data_DatabaseType">DatabaseType</a>> with get

```

**JavaScript**<br />
``` JavaScript
function get_TargetDatabaseType();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="T_GSF_Data_DatabaseType">DatabaseType</a>)

## Remarks
When value is `null`, amendment text will be applied to all database types.

## See Also


#### Reference
<a href="T_GSF_Data_Model_AmendExpressionAttribute">AmendExpressionAttribute Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />