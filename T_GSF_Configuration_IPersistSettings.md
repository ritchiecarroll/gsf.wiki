# IPersistSettings Interface
 

Defines as interface that specifies that this object can persists settings to a config file.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IPersistSettings
```

**VB**<br />
``` VB
Public Interface IPersistSettings
```

**C++**<br />
``` C++
public interface class IPersistSettings
```

**F#**<br />
``` F#
type IPersistSettings =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.IPersistSettings = function();
GSF.Configuration.IPersistSettings.createInterface('GSF.Configuration.IPersistSettings');
```

The IPersistSettings type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_PersistSettings">PersistSettings</a></td><td>
Determines whether the object settings are to be persisted to the config file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category name under which the object settings are persisted in the config file.</td></tr></table>&nbsp;
<a href="#ipersistsettings-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_IPersistSettings_LoadSettings">LoadSettings</a></td><td>
Loads saved settings from the config file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_IPersistSettings_SaveSettings">SaveSettings</a></td><td>
Saves settings to the config file.</td></tr></table>&nbsp;
<a href="#ipersistsettings-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />