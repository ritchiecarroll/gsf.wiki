# CategorizedSettingsBase.UseCategoryAttributes Property 
 

Gets or sets value that determines whether a <a href="http://msdn2.microsoft.com/en-us/library/w0ee2hf1" target="_blank">CategoryAttribute</a> applied to a field or property will be used for the category name.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a>(false)]
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseCategoryAttributes { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>
<<a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a>(false)>
Public Property UseCategoryAttributes As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a>(false)]
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseCategoryAttributes {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
[<<a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a>(false)>]
member UseCategoryAttributes : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_UseCategoryAttributes();
function set_UseCategoryAttributes(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
If UseCategoryAttributes is false, all settings will be placed in section labeled by the <a href="P_GSF_Configuration_CategorizedSettingsBase_CategoryName">CategoryName</a> value; otherwise, if a <a href="http://msdn2.microsoft.com/en-us/library/w0ee2hf1" target="_blank">CategoryAttribute</a> exists on a field or property then the member value will serialized into the configuration file in a section labeled the same as the <a href="http://msdn2.microsoft.com/en-us/library/2bf0ydb5" target="_blank">Category</a> value and if the attribute doesn't exist the member value will serialized into the section labeled by the <a href="P_GSF_Configuration_CategorizedSettingsBase_CategoryName">CategoryName</a> value.

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsBase">CategorizedSettingsBase Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />