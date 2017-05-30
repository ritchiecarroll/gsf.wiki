# SettingsBase.GetSettingName Method 
 

Gets setting name to use for specified field or property.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetSettingName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name
)
```

**VB**<br />
``` VB
Public Function GetSettingName ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetSettingName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name
)
```

**F#**<br />
``` F#
member GetSettingName : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function GetSettingName(name);
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field or property name.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br /><a href="P_GSF_Configuration_SettingNameAttribute_Name">Name</a> applied to specified field or property; or *name* if attribute does not exist.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*name* cannot be null or empty.</td></tr></table>

## Remarks
Field or property name will be used for setting name unless user applied a <a href="T_GSF_Configuration_SettingNameAttribute">SettingNameAttribute</a> on the field or property to override name used to serialize value in configuration file.

## See Also


#### Reference
<a href="T_GSF_Configuration_SettingsBase">SettingsBase Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />