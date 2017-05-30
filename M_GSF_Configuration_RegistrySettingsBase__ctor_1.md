# RegistrySettingsBase Constructor (String, String, Boolean, Boolean, Boolean)
 

Creates a new instance of the <a href="T_GSF_Configuration_RegistrySettingsBase">RegistrySettingsBase</a> class for the application's registry based settings.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected RegistrySettingsBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> rootPath,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> keyName,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useCategoryAttributes,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requireSerializeSettingAttribute,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialize
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	rootPath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	keyName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	useCategoryAttributes As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	requireSerializeSettingAttribute As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	initialize As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
protected:
RegistrySettingsBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ rootPath, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ keyName, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useCategoryAttributes, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requireSerializeSettingAttribute, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialize
)
```

**F#**<br />
``` F#
new : 
        rootPath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        keyName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        useCategoryAttributes : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        requireSerializeSettingAttribute : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        initialize : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> RegistrySettingsBase
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.RegistrySettingsBase = function(rootPath, keyName, useCategoryAttributes, requireSerializeSettingAttribute, initialize);
```


#### Parameters
&nbsp;<dl><dt>rootPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Defines the root registry path used to access settings in the registry (e.g., "HKEY_CURRENT_USER\\Software\\My Company\\My Product\\").</dd><dt>keyName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Defines the name of default key used to access settings in the registry (e.g., "General Settings").</dd><dt>useCategoryAttributes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if category attributes will be used for the registry key names.</dd><dt>requireSerializeSettingAttribute</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Assigns flag that determines if <a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a> is required to exist before a field or property is serialized to the registry.</dd><dt>initialize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if <a href="M_GSF_Configuration_SettingsBase_Initialize">Initialize()</a> method should be called from constructor.</dd></dl>

## Remarks

If *useCategoryAttributes* is false, all settings will be placed in section labeled by the *keyName* value; otherwise, if a <a href="http://msdn2.microsoft.com/en-us/library/w0ee2hf1" target="_blank">CategoryAttribute</a> exists on a field or property then the member value will serialized into the registry in a section labeled the same as the <a href="http://msdn2.microsoft.com/en-us/library/2bf0ydb5" target="_blank">Category</a> value and if the attribute doesn't exist the member value will serialized into the section labeled by the *keyName* value.

Note that some .NET languages (e.g., Visual Basic) will not initialize member elements before call to constuctor, in this case *initialize* should be set to `false`, then the <a href="M_GSF_Configuration_SettingsBase_Initialize">Initialize()</a> method should be called manually after all properties have been initialized. Alternately, consider using the <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> on the fields or properties and this will be used to initialize the values.


## See Also


#### Reference
<a href="T_GSF_Configuration_RegistrySettingsBase">RegistrySettingsBase Class</a><br /><a href="Overload_GSF_Configuration_RegistrySettingsBase__ctor">RegistrySettingsBase Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />