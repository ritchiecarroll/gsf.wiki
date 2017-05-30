# ArchiveFile.SaveSettings Method 
 

Saves settings for the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> to the config file if the <a href="P_GSF_Historian_Files_ArchiveFile_PersistSettings">PersistSettings</a> property is set to true.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SaveSettings()
```

**VB**<br />
``` VB
Public Sub SaveSettings
```

**C++**<br />
``` C++
public:
virtual void SaveSettings() sealed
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
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/ms134182" target="_blank">ConfigurationErrorsException</a></td><td><a href="P_GSF_Historian_Files_ArchiveFile_SettingsCategory">SettingsCategory</a> has a value of null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />