# CategorizedSettingsBase.ConfigFile Property 
 

Gets or sets reference to working configuration file.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a> ConfigFile { get; set; }
```

**VB**<br />
``` VB
Protected Property ConfigFile As <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a>
	Get
	Set
```

**C++**<br />
``` C++
protected:
property <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a>^ ConfigFile {
	<a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a>^ get ();
	void set (<a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a>^ value);
}
```

**F#**<br />
``` F#
member ConfigFile : <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ConfigFile();
function set_ConfigFile(value);
```


#### Property Value
Type: <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8w0s4024" target="_blank">NullReferenceException</a></td><td>value cannot be null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsBase">CategorizedSettingsBase Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />