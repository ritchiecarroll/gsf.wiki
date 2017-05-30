# ServerBase.LoadSettings Method 
 

Loads saved server settings from the config file if the <a href="P_GSF_Communication_ServerBase_PersistSettings">PersistSettings</a> property is set to true.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void LoadSettings()
```

**VB**<br />
``` VB
Public Overridable Sub LoadSettings
```

**C++**<br />
``` C++
public:
virtual void LoadSettings()
```

**F#**<br />
``` F#
abstract LoadSettings : unit -> unit 
override LoadSettings : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function LoadSettings();
```


#### Implements
<a href="M_GSF_Configuration_IPersistSettings_LoadSettings">IPersistSettings.LoadSettings()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/ms134182" target="_blank">ConfigurationErrorsException</a></td><td><a href="P_GSF_Communication_ServerBase_SettingsCategory">SettingsCategory</a> has a value of null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />