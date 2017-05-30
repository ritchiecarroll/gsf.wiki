# CategorizedSettingsElementCollection.Add Method (String, Object, String, Boolean, SettingScope)
 

Adds a new <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object if one does not exist.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Add(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> value,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> description,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> encryptValue,
	<a href="T_GSF_Configuration_SettingScope">SettingScope</a> scope
)
```

**VB**<br />
``` VB
Public Sub Add ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	description As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	encryptValue As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	scope As <a href="T_GSF_Configuration_SettingScope">SettingScope</a>
)
```

**C++**<br />
``` C++
public:
void Add(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ value, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ description, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> encryptValue, 
	<a href="T_GSF_Configuration_SettingScope">SettingScope</a> scope
)
```

**F#**<br />
``` F#
member Add : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        description : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        encryptValue : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        scope : <a href="T_GSF_Configuration_SettingScope">SettingScope</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Add(name, value, description, encryptValue, scope);
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Value of the <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object.</dd><dt>description</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Description of the <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object.</dd><dt>encryptValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the Value of <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object is to be encrypted; otherwise false.</dd><dt>scope</dt><dd>Type: <a href="T_GSF_Configuration_SettingScope">GSF.Configuration.SettingScope</a><br />One of the <a href="T_GSF_Configuration_SettingScope">SettingScope</a> values.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection Class</a><br /><a href="Overload_GSF_Configuration_CategorizedSettingsElementCollection_Add">Add Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />