# Export.FindSetting Method 
 

Returns the <a href="T_GSF_Historian_Exporters_ExportSetting">ExportSetting</a> for the specified *settingName* from the <a href="P_GSF_Historian_Exporters_Export_Settings">Settings</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_Exporters_ExportSetting">ExportSetting</a> FindSetting(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> settingName
)
```

**VB**<br />
``` VB
Public Function FindSetting ( 
	settingName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Historian_Exporters_ExportSetting">ExportSetting</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Historian_Exporters_ExportSetting">ExportSetting</a>^ FindSetting(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ settingName
)
```

**F#**<br />
``` F#
member FindSetting : 
        settingName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Historian_Exporters_ExportSetting">ExportSetting</a> 

```

**JavaScript**<br />
``` JavaScript
function FindSetting(settingName);
```


#### Parameters
&nbsp;<dl><dt>settingName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /><a href="P_GSF_Historian_Exporters_ExportSetting_Name">Name</a> of the <a href="T_GSF_Historian_Exporters_ExportSetting">ExportSetting</a> to be retrieved.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_Exporters_ExportSetting">ExportSetting</a><br />An <a href="T_GSF_Historian_Exporters_ExportSetting">ExportSetting</a> object if a match is found; otherwise null.

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_Export">Export Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />