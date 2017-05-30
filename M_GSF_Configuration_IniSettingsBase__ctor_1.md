# IniSettingsBase Constructor (String, String)
 

Creates a new instance of the <a href="T_GSF_Configuration_IniSettingsBase">IniSettingsBase</a> class for the application's INI file.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected IniSettingsBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> iniFileName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sectionName
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	iniFileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	sectionName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
IniSettingsBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ iniFileName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sectionName
)
```

**F#**<br />
``` F#
new : 
        iniFileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        sectionName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> IniSettingsBase
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.IniSettingsBase = function(iniFileName, sectionName);
```


#### Parameters
&nbsp;<dl><dt>iniFileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of INI file to use for accessing settings.</dd><dt>sectionName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of default section to use to get and set settings from INI file.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Configuration_IniSettingsBase">IniSettingsBase Class</a><br /><a href="Overload_GSF_Configuration_IniSettingsBase__ctor">IniSettingsBase Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />