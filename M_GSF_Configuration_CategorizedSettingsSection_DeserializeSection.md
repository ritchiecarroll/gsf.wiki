# CategorizedSettingsSection.DeserializeSection Method 
 

Reads XML from the configuration file.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void DeserializeSection(
	<a href="http://msdn2.microsoft.com/en-us/library/b8a5e1s5" target="_blank">XmlReader</a> reader
)
```

**VB**<br />
``` VB
Protected Overrides Sub DeserializeSection ( 
	reader As <a href="http://msdn2.microsoft.com/en-us/library/b8a5e1s5" target="_blank">XmlReader</a>
)
```

**C++**<br />
``` C++
protected:
virtual void DeserializeSection(
	<a href="http://msdn2.microsoft.com/en-us/library/b8a5e1s5" target="_blank">XmlReader</a>^ reader
) override
```

**F#**<br />
``` F#
abstract DeserializeSection : 
        reader : <a href="http://msdn2.microsoft.com/en-us/library/b8a5e1s5" target="_blank">XmlReader</a> -> unit 
override DeserializeSection : 
        reader : <a href="http://msdn2.microsoft.com/en-us/library/b8a5e1s5" target="_blank">XmlReader</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function DeserializeSection(reader);
```


#### Parameters
&nbsp;<dl><dt>reader</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b8a5e1s5" target="_blank">System.Xml.XmlReader</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/b8a5e1s5" target="_blank">XmlReader</a> object, which reads from the configuration file.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsSection">CategorizedSettingsSection Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />