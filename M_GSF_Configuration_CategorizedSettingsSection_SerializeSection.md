# CategorizedSettingsSection.SerializeSection Method 
 

Creates an XML string containing an unmerged view of the <a href="http://msdn2.microsoft.com/en-us/library/x0kca287" target="_blank">ConfigurationSection</a> object as a single section to write to a file.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> SerializeSection(
	<a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> parentElement,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name,
	<a href="http://msdn2.microsoft.com/en-us/library/ms134298" target="_blank">ConfigurationSaveMode</a> saveMode
)
```

**VB**<br />
``` VB
Protected Overrides Function SerializeSection ( 
	parentElement As <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>,
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	saveMode As <a href="http://msdn2.microsoft.com/en-us/library/ms134298" target="_blank">ConfigurationSaveMode</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ SerializeSection(
	<a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a>^ parentElement, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms134298" target="_blank">ConfigurationSaveMode</a> saveMode
) override
```

**F#**<br />
``` F#
abstract SerializeSection : 
        parentElement : <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> * 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        saveMode : <a href="http://msdn2.microsoft.com/en-us/library/ms134298" target="_blank">ConfigurationSaveMode</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
override SerializeSection : 
        parentElement : <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> * 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        saveMode : <a href="http://msdn2.microsoft.com/en-us/library/ms134298" target="_blank">ConfigurationSaveMode</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
```

**JavaScript**<br />
``` JavaScript
function SerializeSection(parentElement, name, saveMode);
```


#### Parameters
&nbsp;<dl><dt>parentElement</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">System.Configuration.ConfigurationElement</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/kyx77cz3" target="_blank">ConfigurationElement</a> instance to use as the parent when performing the un-merge.</dd><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the section to create.</dd><dt>saveMode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms134298" target="_blank">System.Configuration.ConfigurationSaveMode</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/ms134298" target="_blank">ConfigurationSaveMode</a> instance to use when writing to a string.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />An XML string containing an unmerged view of the <a href="http://msdn2.microsoft.com/en-us/library/x0kca287" target="_blank">ConfigurationSection</a> object.

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsSection">CategorizedSettingsSection Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />