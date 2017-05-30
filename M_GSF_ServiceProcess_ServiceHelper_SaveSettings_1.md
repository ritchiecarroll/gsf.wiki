# ServiceHelper.SaveSettings Method (Boolean)
 

Saves settings of the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a> to the config file if the <a href="P_GSF_ServiceProcess_ServiceHelper_PersistSettings">PersistSettings</a> property is set to true.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SaveSettings(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeServiceComponents
)
```

**VB**<br />
``` VB
Public Sub SaveSettings ( 
	includeServiceComponents As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
void SaveSettings(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeServiceComponents
)
```

**F#**<br />
``` F#
member SaveSettings : 
        includeServiceComponents : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function SaveSettings(includeServiceComponents);
```


#### Parameters
&nbsp;<dl><dt>includeServiceComponents</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A boolean value that indicates whether the settings of <a href="P_GSF_ServiceProcess_ServiceHelper_ServiceComponents">ServiceComponents</a> are to be saved.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/ms134182" target="_blank">ConfigurationErrorsException</a></td><td><a href="P_GSF_ServiceProcess_ServiceHelper_SettingsCategory">SettingsCategory</a> has a value of null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="Overload_GSF_ServiceProcess_ServiceHelper_SaveSettings">SaveSettings Overload</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />