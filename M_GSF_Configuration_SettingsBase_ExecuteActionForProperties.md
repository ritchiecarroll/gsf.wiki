# SettingsBase.ExecuteActionForProperties Method 
 

Executes specified action over all public derived class properties.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)]
protected void ExecuteActionForProperties(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>> propertyAction,
	<a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a> isGetOrSet
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>
Protected Sub ExecuteActionForProperties ( 
	propertyAction As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>),
	isGetOrSet As <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a>
)
```

**C++**<br />
``` C++
protected:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Advanced)]
void ExecuteActionForProperties(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>^>^ propertyAction, 
	<a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a> isGetOrSet
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>]
member ExecuteActionForProperties : 
        propertyAction : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>> * 
        isGetOrSet : <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ExecuteActionForProperties(propertyAction, isGetOrSet);
```


#### Parameters
&nbsp;<dl><dt>propertyAction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>)<br />Action to execute for all properties.</dd><dt>isGetOrSet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">System.Reflection.BindingFlags</a><br /><a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">GetProperty</a> or <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">SetProperty</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Configuration_SettingsBase">SettingsBase Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />