# CategorizedSettingsBase(*TValueExpressionAttribute*, *TCategorizedSettings*) Constructor (ConfigurationFile, String, Boolean, Boolean, Boolean, TypeRegistry)
 

Creates a new instance of the <a href="T_GSF_Configuration_CategorizedSettingsBase_2">CategorizedSettingsBase(TValueExpressionAttribute, TCategorizedSettings)</a> class for the application's configuration file.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected CategorizedSettingsBase(
	<a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a> configFile,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> categoryName,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useCategoryAttributes,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requireSerializeSettingAttribute,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialize,
	TypeRegistry typeRegistry = null
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	configFile As <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a>,
	categoryName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	useCategoryAttributes As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	requireSerializeSettingAttribute As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	initialize As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	Optional typeRegistry As TypeRegistry = Nothing
)
```

**C++**<br />
``` C++
protected:
CategorizedSettingsBase(
	<a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a>^ configFile, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ categoryName, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useCategoryAttributes, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requireSerializeSettingAttribute, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialize, 
	TypeRegistry^ typeRegistry = nullptr
)
```

**F#**<br />
``` F#
new : 
        configFile : <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a> * 
        categoryName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        useCategoryAttributes : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        requireSerializeSettingAttribute : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        initialize : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?typeRegistry : TypeRegistry 
(* Defaults:
        let _typeRegistry = defaultArg typeRegistry null
*)
-> CategorizedSettingsBase
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.CategorizedSettingsBase = function(configFile, categoryName, useCategoryAttributes, requireSerializeSettingAttribute, initialize, typeRegistry);
```


#### Parameters
&nbsp;<dl><dt>configFile</dt><dd>Type: <a href="T_GSF_Configuration_ConfigurationFile">GSF.Configuration.ConfigurationFile</a><br />Configuration file used for accessing settings.</dd><dt>categoryName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of default category to use to get and set settings from configuration file.</dd><dt>useCategoryAttributes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if category attributes will be used for category names.</dd><dt>requireSerializeSettingAttribute</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Assigns flag that determines if <a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a> is required to exist before a field or property is serialized to the configuration file.</dd><dt>initialize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if <a href="M_GSF_Configuration_SettingsBase_Initialize">Initialize()</a> method should be called from constructor.</dd><dt>typeRegistry (Optional)</dt><dd>Type: TypeRegistry<br />Type registry to use when parsing *TValueExpressionAttribute* instances, or `null` to use <a href="P_GSF_ComponentModel_ValueExpressionParser_DefaultTypeRegistry">DefaultTypeRegistry</a>.</dd></dl>

## Remarks

If *useCategoryAttributes* is false, all settings will be placed in section labeled by the *categoryName* value; otherwise, if a <a href="http://msdn2.microsoft.com/en-us/library/w0ee2hf1" target="_blank">CategoryAttribute</a> exists on a field or property then the member value will serialized into the configuration file in a section labeled the same as the <a href="http://msdn2.microsoft.com/en-us/library/2bf0ydb5" target="_blank">Category</a> value and if the attribute doesn't exist the member value will serialized into the section labeled by the *categoryName* value.

Note that some .NET languages (e.g., Visual Basic) will not initialize member elements before call to constructor, in this case *initialize* should be set to `false`, then the <a href="M_GSF_Configuration_SettingsBase_Initialize">Initialize()</a> method should be called manually after all properties have been initialized. Alternately, consider using the <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> on the fields or properties and this will be used to initialize the values.


## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsBase_2">CategorizedSettingsBase(TValueExpressionAttribute, TCategorizedSettings) Class</a><br /><a href="Overload_GSF_Configuration_CategorizedSettingsBase_2__ctor">CategorizedSettingsBase(TValueExpressionAttribute, TCategorizedSettings) Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />