# ConnectionStringParser(*TParameterAttribute*).TypeRegistry Property 
 

Gets or sets TypeRegistry instance used for evaluating encountered instances of the <a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a> on modeled connection string values that are marked with *TParameterAttribute*.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static TypeRegistry TypeRegistry { get; set; }
```

**VB**<br />
``` VB
Public Shared Property TypeRegistry As TypeRegistry
	Get
	Set
```

**C++**<br />
``` C++
public:
static property TypeRegistry^ TypeRegistry {
	TypeRegistry^ get ();
	void set (TypeRegistry^ value);
}
```

**F#**<br />
``` F#
static member TypeRegistry : TypeRegistry with get, set

```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.ConnectionStringParser.get_TypeRegistry = function();
GSF.Configuration.ConnectionStringParser.set_TypeRegistry = function(value);
```


#### Property Value
Type: TypeRegistry

## Remarks
Accessing this property will create a unique type registry for the current attribute type *TParameterAttribute* which will initially contain the values found in the <a href="P_GSF_ComponentModel_ValueExpressionParser_DefaultTypeRegistry">DefaultTypeRegistry</a> and can be augmented with custom types. Set to `null` to restore use of the default type registry.

## See Also


#### Reference
<a href="T_GSF_Configuration_ConnectionStringParser_1">ConnectionStringParser(TParameterAttribute) Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />