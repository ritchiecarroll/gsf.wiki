# CategorizedSettingsElement.Update Method (Object, String, Boolean, SettingScope)
 

Updates setting information.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Update(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> value,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> description,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> encrypted,
	<a href="T_GSF_Configuration_SettingScope">SettingScope</a> scope
)
```

**VB**<br />
``` VB
Public Sub Update ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	description As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	encrypted As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	scope As <a href="T_GSF_Configuration_SettingScope">SettingScope</a>
)
```

**C++**<br />
``` C++
public:
void Update(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ value, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ description, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> encrypted, 
	<a href="T_GSF_Configuration_SettingScope">SettingScope</a> scope
)
```

**F#**<br />
``` F#
member Update : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        description : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        encrypted : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        scope : <a href="T_GSF_Configuration_SettingScope">SettingScope</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Update(value, description, encrypted, scope);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />New setting value.</dd><dt>description</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />New setting description.</dd><dt>encrypted</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A boolean value that indicated whether the new setting value is to be encrypted.</dd><dt>scope</dt><dd>Type: <a href="T_GSF_Configuration_SettingScope">GSF.Configuration.SettingScope</a><br />One of the <a href="T_GSF_Configuration_SettingScope">SettingScope</a> values.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement Class</a><br /><a href="Overload_GSF_Configuration_CategorizedSettingsElement_Update">Update Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />