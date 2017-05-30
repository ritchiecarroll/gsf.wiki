# RegistrySettingsBase Constructor (String, String)
 

Creates a new instance of the <a href="T_GSF_Configuration_RegistrySettingsBase">RegistrySettingsBase</a> class for the application's registry based settings.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected RegistrySettingsBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> rootPath,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> keyName
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	rootPath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	keyName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
RegistrySettingsBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ rootPath, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ keyName
)
```

**F#**<br />
``` F#
new : 
        rootPath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        keyName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> RegistrySettingsBase
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.RegistrySettingsBase = function(rootPath, keyName);
```


#### Parameters
&nbsp;<dl><dt>rootPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Defines the root registry path used to access settings in the registry (e.g., "HKEY_CURRENT_USER\\Software\\My Company\\My Product\\").</dd><dt>keyName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Defines the name of default key used to access settings in the registry (e.g., "General Settings").</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Configuration_RegistrySettingsBase">RegistrySettingsBase Class</a><br /><a href="Overload_GSF_Configuration_RegistrySettingsBase__ctor">RegistrySettingsBase Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />