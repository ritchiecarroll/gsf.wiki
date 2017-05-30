# CategorizedSettingsElementCollection.GetElementKey Method 
 

Gets the key for a <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> GetElementKey(
	<a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> element
)
```

**VB**<br />
``` VB
Protected Overrides Function GetElementKey ( 
	element As <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ GetElementKey(
	<a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>^ element
) override
```

**F#**<br />
``` F#
abstract GetElementKey : 
        element : <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> 
override GetElementKey : 
        element : <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> 
```

**JavaScript**<br />
``` JavaScript
function GetElementKey(element);
```


#### Parameters
&nbsp;<dl><dt>element</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">System.Configuration.ConfigurationElement</a><br /><a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object whose key is to be retrieved.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />String key value for a <a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement</a> object.

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsElementCollection">CategorizedSettingsElementCollection Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />