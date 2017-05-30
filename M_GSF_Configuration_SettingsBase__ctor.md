# SettingsBase Constructor 
 

Creates a new instance of the <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a> class for the application's configuration file.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected SettingsBase(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requireSerializeSettingAttribute
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	requireSerializeSettingAttribute As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
protected:
SettingsBase(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> requireSerializeSettingAttribute
)
```

**F#**<br />
``` F#
new : 
        requireSerializeSettingAttribute : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> SettingsBase
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.SettingsBase = function(requireSerializeSettingAttribute);
```


#### Parameters
&nbsp;<dl><dt>requireSerializeSettingAttribute</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Assigns flag that determines if <a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a> is required to exist before a field or property is serialized to the configuration file.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Configuration_SettingsBase">SettingsBase Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />