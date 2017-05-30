# SettingsBase.RequireSerializeSettingAttribute Property 
 

Gets or sets flag that determines if <a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a> is required to exist before a field or property is serialized to the configuration file; defaults to False.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a>(false)]
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RequireSerializeSettingAttribute { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>
<<a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a>(false)>
Public Property RequireSerializeSettingAttribute As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a>(false)]
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RequireSerializeSettingAttribute {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
[<<a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a>(false)>]
member RequireSerializeSettingAttribute : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_RequireSerializeSettingAttribute();
function set_RequireSerializeSettingAttribute(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="T_GSF_Configuration_SettingsBase">SettingsBase Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />