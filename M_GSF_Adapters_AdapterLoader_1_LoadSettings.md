# AdapterLoader(*T*).LoadSettings Method 
 

Loads saved <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a> settings from the config file if the <a href="P_GSF_Adapters_AdapterLoader_1_PersistSettings">PersistSettings</a> property is set to true.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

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
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/ms134182" target="_blank">ConfigurationErrorsException</a></td><td><a href="P_GSF_Adapters_AdapterLoader_1_SettingsCategory">SettingsCategory</a> has a value of null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T) Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />