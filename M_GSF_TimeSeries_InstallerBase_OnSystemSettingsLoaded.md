# InstallerBase.OnSystemSettingsLoaded Method 
 

Called when system settings are loaded.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnSystemSettingsLoaded(
	<a href="http://msdn2.microsoft.com/en-us/library/6kza7w4k" target="_blank">XmlDocument</a> configurationFile,
	<a href="http://msdn2.microsoft.com/en-us/library/bxz4hfh3" target="_blank">XmlNode</a> systemSettingsNode
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnSystemSettingsLoaded ( 
	configurationFile As <a href="http://msdn2.microsoft.com/en-us/library/6kza7w4k" target="_blank">XmlDocument</a>,
	systemSettingsNode As <a href="http://msdn2.microsoft.com/en-us/library/bxz4hfh3" target="_blank">XmlNode</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnSystemSettingsLoaded(
	<a href="http://msdn2.microsoft.com/en-us/library/6kza7w4k" target="_blank">XmlDocument</a>^ configurationFile, 
	<a href="http://msdn2.microsoft.com/en-us/library/bxz4hfh3" target="_blank">XmlNode</a>^ systemSettingsNode
)
```

**F#**<br />
``` F#
abstract OnSystemSettingsLoaded : 
        configurationFile : <a href="http://msdn2.microsoft.com/en-us/library/6kza7w4k" target="_blank">XmlDocument</a> * 
        systemSettingsNode : <a href="http://msdn2.microsoft.com/en-us/library/bxz4hfh3" target="_blank">XmlNode</a> -> unit 
override OnSystemSettingsLoaded : 
        configurationFile : <a href="http://msdn2.microsoft.com/en-us/library/6kza7w4k" target="_blank">XmlDocument</a> * 
        systemSettingsNode : <a href="http://msdn2.microsoft.com/en-us/library/bxz4hfh3" target="_blank">XmlNode</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnSystemSettingsLoaded(configurationFile, systemSettingsNode);
```


#### Parameters
&nbsp;<dl><dt>configurationFile</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6kza7w4k" target="_blank">System.Xml.XmlDocument</a><br />Open xml document containing configuration settings.</dd><dt>systemSettingsNode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bxz4hfh3" target="_blank">System.Xml.XmlNode</a><br />Xml node containing system settings.</dd></dl>

## Remarks
This method will only be called if implementor overrides <a href="P_GSF_TimeSeries_InstallerBase_ConfigurationName">ConfigurationName</a> with a valid config name.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_InstallerBase">InstallerBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />