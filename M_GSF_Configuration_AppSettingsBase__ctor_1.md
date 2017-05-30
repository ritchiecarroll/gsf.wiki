# AppSettingsBase Constructor (ConfigurationFile, Boolean, Boolean)
 

Creates a new instance of the <a href="T_GSF_Configuration_AppSettingsBase">AppSettingsBase</a> class for the application's configuration file.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected AppSettingsBase(
	<a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a> configFile,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requireSerializeSettingAttribute,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialize
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	configFile As <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a>,
	requireSerializeSettingAttribute As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	initialize As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
protected:
AppSettingsBase(
	<a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a>^ configFile, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requireSerializeSettingAttribute, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialize
)
```

**F#**<br />
``` F#
new : 
        configFile : <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a> * 
        requireSerializeSettingAttribute : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        initialize : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> AppSettingsBase
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.AppSettingsBase = function(configFile, requireSerializeSettingAttribute, initialize);
```


#### Parameters
&nbsp;<dl><dt>configFile</dt><dd>Type: <a href="T_GSF_Configuration_ConfigurationFile">GSF.Configuration.ConfigurationFile</a><br />Configuration file used for accessing settings.</dd><dt>requireSerializeSettingAttribute</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Assigns flag that determines if <a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a> is required to exist before a field or property is serialized to the configuration file.</dd><dt>initialize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if <a href="M_GSF_Configuration_SettingsBase_Initialize">Initialize()</a> method should be called from constructor.</dd></dl>

## Remarks
Note that some .NET languages (e.g., Visual Basic) will not initialize member elements before call to constuctor, in this case *initialize* should be set to `false`, then the <a href="M_GSF_Configuration_SettingsBase_Initialize">Initialize()</a> method should be called manually after all properties have been initialized. Alternately, consider using the <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> on the fields or properties and this will be used to initialize the values.

## See Also


#### Reference
<a href="T_GSF_Configuration_AppSettingsBase">AppSettingsBase Class</a><br /><a href="Overload_GSF_Configuration_AppSettingsBase__ctor">AppSettingsBase Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />