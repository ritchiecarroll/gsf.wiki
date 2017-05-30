# CategorizedSettingsBase(*TValueExpressionAttribute*, *TCategorizedSettings*) Constructor (String, TypeRegistry)
 

Creates a new instance of the <a href="T_GSF_Configuration_CategorizedSettingsBase_2">CategorizedSettingsBase(TValueExpressionAttribute, TCategorizedSettings)</a> class for the application's configuration file.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected CategorizedSettingsBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> categoryName,
	TypeRegistry typeRegistry = null
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	categoryName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional typeRegistry As TypeRegistry = Nothing
)
```

**C++**<br />
``` C++
protected:
CategorizedSettingsBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ categoryName, 
	TypeRegistry^ typeRegistry = nullptr
)
```

**F#**<br />
``` F#
new : 
        categoryName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?typeRegistry : TypeRegistry 
(* Defaults:
        let _typeRegistry = defaultArg typeRegistry null
*)
-> CategorizedSettingsBase
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.CategorizedSettingsBase = function(categoryName, typeRegistry);
```


#### Parameters
&nbsp;<dl><dt>categoryName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of default category to use to get and set settings from configuration file.</dd><dt>typeRegistry (Optional)</dt><dd>Type: TypeRegistry<br />Type registry to use when parsing *TValueExpressionAttribute* instances, or `null` to use <a href="P_GSF_ComponentModel_ValueExpressionParser_DefaultTypeRegistry">DefaultTypeRegistry</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsBase_2">CategorizedSettingsBase(TValueExpressionAttribute, TCategorizedSettings) Class</a><br /><a href="Overload_GSF_Configuration_CategorizedSettingsBase_2__ctor">CategorizedSettingsBase(TValueExpressionAttribute, TCategorizedSettings) Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />