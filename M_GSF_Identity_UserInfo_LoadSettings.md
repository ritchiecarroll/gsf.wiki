# UserInfo.LoadSettings Method 
 

Loads saved settings for the <a href="T_GSF_Identity_UserInfo">UserInfo</a> object from the config file if the <a href="P_GSF_Identity_UserInfo_PersistSettings">PersistSettings</a> property is set to true.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void LoadSettings()
```

**VB**<br />
``` VB
Public Sub LoadSettings
```

**C++**<br />
``` C++
public:
virtual void LoadSettings() sealed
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
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/ms134182" target="_blank">ConfigurationErrorsException</a></td><td><a href="P_GSF_Identity_UserInfo_SettingsCategory">SettingsCategory</a> has a value of null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />