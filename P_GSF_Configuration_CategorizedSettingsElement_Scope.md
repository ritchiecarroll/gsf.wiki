# CategorizedSettingsElement.Scope Property 
 

Gets or sets the <a href="T_GSF_Configuration_SettingScope">SettingScope</a>.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/k92ha214" target="_blank">ConfigurationPropertyAttribute</a>("scope", IsRequired = false, DefaultValue = <a href="T_GSF_Configuration_SettingScope">SettingScope</a>.Application)]
public <a href="T_GSF_Configuration_SettingScope">SettingScope</a> Scope { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/k92ha214" target="_blank">ConfigurationPropertyAttribute</a>("scope", IsRequired := false, DefaultValue := <a href="T_GSF_Configuration_SettingScope">SettingScope</a>.Application)>
Public Property Scope As <a href="T_GSF_Configuration_SettingScope">SettingScope</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/k92ha214" target="_blank">ConfigurationPropertyAttribute</a>(L"scope", IsRequired = false, DefaultValue = <a href="T_GSF_Configuration_SettingScope">SettingScope</a>::Application)]
property <a href="T_GSF_Configuration_SettingScope">SettingScope</a> Scope {
	<a href="T_GSF_Configuration_SettingScope">SettingScope</a> get ();
	void set (<a href="T_GSF_Configuration_SettingScope">SettingScope</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/k92ha214" target="_blank">ConfigurationPropertyAttribute</a>("scope", IsRequired = false, DefaultValue = <a href="T_GSF_Configuration_SettingScope">SettingScope</a>.Application)>]
member Scope : <a href="T_GSF_Configuration_SettingScope">SettingScope</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Scope();
function set_Scope(value);
```


#### Property Value
Type: <a href="T_GSF_Configuration_SettingScope">SettingScope</a>

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />