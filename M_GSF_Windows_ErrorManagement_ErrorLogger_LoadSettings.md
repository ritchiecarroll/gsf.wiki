# ErrorLogger.LoadSettings Method 
 

Loads saved settings for the <a href="T_GSF_Windows_ErrorManagement_ErrorLogger">ErrorLogger</a> object from the config file if the <a href="P_GSF_ErrorManagement_ErrorLogger_PersistSettings">PersistSettings</a> property is set to true.

**Namespace:**&nbsp;<a href="N_GSF_Windows_ErrorManagement">GSF.Windows.ErrorManagement</a><br />**Assembly:**&nbsp;GSF.Windows (in GSF.Windows.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void LoadSettings()
```

**VB**<br />
``` VB
Public Overrides Sub LoadSettings
```

**C++**<br />
``` C++
public:
virtual void LoadSettings() override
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
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/ms134182" target="_blank">ConfigurationErrorsException</a></td><td><a href="P_GSF_ErrorManagement_ErrorLogger_SettingsCategory">SettingsCategory</a> has a value of null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Windows_ErrorManagement_ErrorLogger">ErrorLogger Class</a><br /><a href="N_GSF_Windows_ErrorManagement">GSF.Windows.ErrorManagement Namespace</a><br />