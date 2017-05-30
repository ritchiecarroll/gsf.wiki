# IniSettingsBase Constructor (IniFile, String, Boolean, Boolean, Boolean)
 

Creates a new instance of the <a href="T_GSF_Configuration_IniSettingsBase">IniSettingsBase</a> class for the application's INI file.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected IniSettingsBase(
	<a href="T_GSF_Interop_IniFile">IniFile</a> iniFile,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sectionName,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useCategoryAttributes,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requireSerializeSettingAttribute,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialize
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	iniFile As <a href="T_GSF_Interop_IniFile">IniFile</a>,
	sectionName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	useCategoryAttributes As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	requireSerializeSettingAttribute As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	initialize As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
protected:
IniSettingsBase(
	<a href="T_GSF_Interop_IniFile">IniFile</a>^ iniFile, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sectionName, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useCategoryAttributes, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requireSerializeSettingAttribute, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialize
)
```

**F#**<br />
``` F#
new : 
        iniFile : <a href="T_GSF_Interop_IniFile">IniFile</a> * 
        sectionName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        useCategoryAttributes : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        requireSerializeSettingAttribute : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        initialize : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> IniSettingsBase
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.IniSettingsBase = function(iniFile, sectionName, useCategoryAttributes, requireSerializeSettingAttribute, initialize);
```


#### Parameters
&nbsp;<dl><dt>iniFile</dt><dd>Type: <a href="T_GSF_Interop_IniFile">GSF.Interop.IniFile</a><br />INI file to use for accessing settings.</dd><dt>sectionName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of default section to use to get and set settings from INI file.</dd><dt>useCategoryAttributes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if category attributes will be used for section names.</dd><dt>requireSerializeSettingAttribute</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Assigns flag that determines if <a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a> is required to exist before a field or property is serialized to the INI file.</dd><dt>initialize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if <a href="M_GSF_Configuration_SettingsBase_Initialize">Initialize()</a> method should be called from constructor.</dd></dl>

## Remarks

If *useCategoryAttributes* is false, all settings will be placed in section labeled by the *sectionName* value; otherwise, if a <a href="http://msdn2.microsoft.com/en-us/library/w0ee2hf1" target="_blank">CategoryAttribute</a> exists on a field or property then the member value will serialized into the INI file in a section labeled the same as the <a href="http://msdn2.microsoft.com/en-us/library/2bf0ydb5" target="_blank">Category</a> value and if the attribute doesn't exist the member value will serialized into the section labeled by the *sectionName* value.

Note that some .NET languages (e.g., Visual Basic) will not initialize member elements before call to constuctor, in this case *initialize* should be set to `false`, then the <a href="M_GSF_Configuration_SettingsBase_Initialize">Initialize()</a> method should be called manually after all properties have been initialized. Alternately, consider using the <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> on the fields or properties and this will be used to initialize the values.


## See Also


#### Reference
<a href="T_GSF_Configuration_IniSettingsBase">IniSettingsBase Class</a><br /><a href="Overload_GSF_Configuration_IniSettingsBase__ctor">IniSettingsBase Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />