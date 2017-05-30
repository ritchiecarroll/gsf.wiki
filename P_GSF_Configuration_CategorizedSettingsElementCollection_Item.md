# CategorizedSettingsElementCollection.Item Property (Int32)
 

Gets or sets the <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object at the specified index.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> this[
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a>^ default[<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index] {
	<a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a>^ get (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index);
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a>^ value);
}
```

**F#**<br />
``` F#
member Item : <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Item(index);
function set_Item(value);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Zero-based index for the <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object to retrieve.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a><br />The <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object at the specified index if it exists; otherwise null.

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection Class</a><br /><a href="Overload_GSF_Configuration_CategorizedSettingsElementCollection_Item">Item Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />