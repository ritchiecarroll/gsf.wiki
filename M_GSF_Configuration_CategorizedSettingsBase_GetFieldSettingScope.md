# CategorizedSettingsBase.GetFieldSettingScope Method 
 

Gets the <a href="T_GSF_Configuration_SettingScope">SettingScope</a> specified by <a href="http://msdn2.microsoft.com/en-us/library/zz7y4375" target="_blank">UserScopedSettingAttribute</a>, if any, applied to the specified field or property.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Configuration_SettingScope">SettingScope</a> GetFieldSettingScope(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name
)
```

**VB**<br />
``` VB
Public Function GetFieldSettingScope ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Configuration_SettingScope">SettingScope</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Configuration_SettingScope">SettingScope</a> GetFieldSettingScope(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name
)
```

**F#**<br />
``` F#
member GetFieldSettingScope : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Configuration_SettingScope">SettingScope</a> 

```

**JavaScript**<br />
``` JavaScript
function GetFieldSettingScope(name);
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field or property name.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Configuration_SettingScope">SettingScope</a><br />Description applied to specified field or property; or null if one does not exist.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*name* cannot be null or empty.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsBase">CategorizedSettingsBase Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />