# CategorizedSettingsElementCollection.CreateNewElement Method (String)
 

Creates a new <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> CreateNewElement(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> elementName
)
```

**VB**<br />
``` VB
Protected Overrides Function CreateNewElement ( 
	elementName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>^ CreateNewElement(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ elementName
) override
```

**F#**<br />
``` F#
abstract CreateNewElement : 
        elementName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> 
override CreateNewElement : 
        elementName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> 
```

**JavaScript**<br />
``` JavaScript
function CreateNewElement(elementName);
```


#### Parameters
&nbsp;<dl><dt>elementName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name identifying the <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a><br />Instance of <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a>.

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection Class</a><br /><a href="Overload_GSF_Configuration_CategorizedSettingsElementCollection_CreateNewElement">CreateNewElement Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />