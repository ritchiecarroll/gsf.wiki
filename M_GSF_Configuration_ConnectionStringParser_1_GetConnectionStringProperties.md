# ConnectionStringParser(*TParameterAttribute*).GetConnectionStringProperties Method 
 

Gets the set of properties which are part of the connection string.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a>[] GetConnectionStringProperties(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> settingsObjectType
)
```

**VB**<br />
``` VB
Protected Overrides Function GetConnectionStringProperties ( 
	settingsObjectType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
) As <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a>()
```

**C++**<br />
``` C++
protected:
virtual array<<a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a>^>^ GetConnectionStringProperties(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ settingsObjectType
) override
```

**F#**<br />
``` F#
abstract GetConnectionStringProperties : 
        settingsObjectType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a>[] 
override GetConnectionStringProperties : 
        settingsObjectType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a>[] 
```

**JavaScript**<br />
``` JavaScript
function GetConnectionStringProperties(settingsObjectType);
```


#### Parameters
&nbsp;<dl><dt>settingsObjectType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The type of the settings object used to look up properties via reflection.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a>[]<br />The set of properties which are part of the connection string.

## See Also


#### Reference
<a href="T_GSF_Configuration_ConnectionStringParser_1">ConnectionStringParser(TParameterAttribute) Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />