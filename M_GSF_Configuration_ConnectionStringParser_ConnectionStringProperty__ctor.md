# ConnectionStringParser.ConnectionStringProperty Constructor 
 

Creates a new instance of the <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConnectionStringProperty(
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> propertyInfo,
	TypeRegistry typeRegistry = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	propertyInfo As <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>,
	Optional typeRegistry As TypeRegistry = Nothing
)
```

**C++**<br />
``` C++
public:
ConnectionStringProperty(
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>^ propertyInfo, 
	TypeRegistry^ typeRegistry = nullptr
)
```

**F#**<br />
``` F#
new : 
        propertyInfo : <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> * 
        ?typeRegistry : TypeRegistry 
(* Defaults:
        let _typeRegistry = defaultArg typeRegistry null
*)
-> ConnectionStringProperty
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.ConnectionStringProperty = function(propertyInfo, typeRegistry);
```


#### Parameters
&nbsp;<dl><dt>propertyInfo</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">System.Reflection.PropertyInfo</a><br />The <a href="F_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty_PropertyInfo">PropertyInfo</a> object.</dd><dt>typeRegistry (Optional)</dt><dd>Type: TypeRegistry<br />Type registry to use when parsing <a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a> instances. Set to `null` for default registry.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />