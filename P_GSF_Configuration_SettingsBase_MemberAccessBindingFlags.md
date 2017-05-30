# SettingsBase.MemberAccessBindingFlags Property 
 

Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a> used to access fields and properties of derived class.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)]
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a> MemberAccessBindingFlags { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>
Protected Overridable Property MemberAccessBindingFlags As <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a>
	Get
	Set
```

**C++**<br />
``` C++
protected:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Advanced)]
virtual property <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a> MemberAccessBindingFlags {
	<a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>]
abstract MemberAccessBindingFlags : <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a> with get, set
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>]
override MemberAccessBindingFlags : <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_MemberAccessBindingFlags();
function set_MemberAccessBindingFlags(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a>

## Remarks
Value defaults to `<a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">Public</a> | <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">Instance</a> | <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">DeclaredOnly</a>`.

## See Also


#### Reference
<a href="T_GSF_Configuration_SettingsBase">SettingsBase Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />