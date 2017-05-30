# CategorizedSettingsSection.Item Property (String)
 

Gets the <a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection</a> object representing settings under the specified category name.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection</a> this[
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name
] { get; }
```

**VB**<br />
``` VB
Public ReadOnly Default Property Item ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection</a>^ default[<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name] {
	<a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection</a>^ get (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name);
}
```

**F#**<br />
``` F#
member Item : <a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_Item(name);

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the category whose settings are to be retrieved.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection</a><br /><a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection</a> object with settings under the specified category name.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*name* is null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsSection">CategorizedSettingsSection Class</a><br /><a href="Overload_GSF_Configuration_CategorizedSettingsSection_Item">Item Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />