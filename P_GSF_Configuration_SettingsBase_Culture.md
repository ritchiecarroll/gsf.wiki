# SettingsBase.Culture Property 
 

Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a> to use for the conversion of setting values to and from <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a>(false)]
public <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a> Culture { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>
<<a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a>(false)>
Public Property Culture As <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a>(false)]
property <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a>^ Culture {
	<a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
[<<a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a>(false)>]
member Culture : <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Culture();
function set_Culture(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a>

## See Also


#### Reference
<a href="T_GSF_Configuration_SettingsBase">SettingsBase Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />