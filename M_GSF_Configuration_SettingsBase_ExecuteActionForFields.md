# SettingsBase.ExecuteActionForFields Method 
 

Executes specified action over all public derived class member fields.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)]
protected void ExecuteActionForFields(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a>> fieldAction
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>
Protected Sub ExecuteActionForFields ( 
	fieldAction As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a>)
)
```

**C++**<br />
``` C++
protected:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Advanced)]
void ExecuteActionForFields(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a>^>^ fieldAction
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>]
member ExecuteActionForFields : 
        fieldAction : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a>> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ExecuteActionForFields(fieldAction);
```


#### Parameters
&nbsp;<dl><dt>fieldAction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a>)<br />Action to execute for all derived class member fields.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Configuration_SettingsBase">SettingsBase Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />