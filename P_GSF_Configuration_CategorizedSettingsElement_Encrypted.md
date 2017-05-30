# CategorizedSettingsElement.Encrypted Property 
 

Gets or sets a boolean value that indicates whether the setting value is to be encrypted.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/k92ha214" target="_blank">ConfigurationPropertyAttribute</a>("encrypted", IsRequired = true, DefaultValue = false)]
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Encrypted { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/k92ha214" target="_blank">ConfigurationPropertyAttribute</a>("encrypted", IsRequired := true, DefaultValue := false)>
Public Property Encrypted As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/k92ha214" target="_blank">ConfigurationPropertyAttribute</a>(L"encrypted", IsRequired = true, DefaultValue = false)]
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Encrypted {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/k92ha214" target="_blank">ConfigurationPropertyAttribute</a>("encrypted", IsRequired = true, DefaultValue = false)>]
member Encrypted : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Encrypted();
function set_Encrypted(value);
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true, if the setting value is to be encrypted; otherwise false.

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />