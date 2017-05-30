# IsamDataFileBase(*T*).SaveSettings Method 
 

Saves settings of the file to the config file if the <a href="P_GSF_IO_IsamDataFileBase_1_PersistSettings">PersistSettings</a> property is set to true.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void SaveSettings()
```

**VB**<br />
``` VB
Public Overridable Sub SaveSettings
```

**C++**<br />
``` C++
public:
virtual void SaveSettings()
```

**F#**<br />
``` F#
abstract SaveSettings : unit -> unit 
override SaveSettings : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function SaveSettings();
```


#### Implements
<a href="M_GSF_Configuration_IPersistSettings_SaveSettings">IPersistSettings.SaveSettings()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/ms134182" target="_blank">ConfigurationErrorsException</a></td><td><a href="P_GSF_IO_IsamDataFileBase_1_SettingsCategory">SettingsCategory</a> has a value of null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T) Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />