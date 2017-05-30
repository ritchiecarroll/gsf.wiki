# SecurityProviderBase.SettingsCategory Property 
 

Gets or sets the category under which security provider settings are to be saved to the config file if the <a href="P_GSF_Security_SecurityProviderBase_PersistSettings">PersistSettings</a> property is set to true.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> SettingsCategory { get; set; }
```

**VB**<br />
``` VB
Public Property SettingsCategory As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ SettingsCategory {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value) sealed;
}
```

**F#**<br />
``` F#
abstract SettingsCategory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
override SettingsCategory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_SettingsCategory();
function set_SettingsCategory(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

#### Implements
<a href="P_GSF_Configuration_IPersistSettings_SettingsCategory">IPersistSettings.SettingsCategory</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The value being assigned is a null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />