# CategorizedSettingsElementCollection.Item Property (String, Boolean)
 

Gets the <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object with the specified name.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> this[
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ensureExistance
] { get; }
```

**VB**<br />
``` VB
Public ReadOnly Default Property Item ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ensureExistance As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a>^ default[<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ensureExistance] {
	<a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a>^ get (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ensureExistance);
}
```

**F#**<br />
``` F#
member Item : <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_Item(name, ensureExistance);

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object to retrieve.</dd><dt>ensureExistance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object is to be created if it does not exist; otherwise false.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a><br />The <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object with the specified name if it exists; otherwise null.

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection Class</a><br /><a href="Overload_GSF_Configuration_CategorizedSettingsElementCollection_Item">Item Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />